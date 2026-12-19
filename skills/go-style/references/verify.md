# Verifying readability and performance

Commands and pitfalls for proving a Go change keeps its performance. Replace
`./pkg/foo` with the package you are changing. Run benchmarks on an otherwise
idle machine, and keep the baseline and comparison runs on the same machine.

## Decide what must stay true

Write down the observable rule and what a caller may rely on before changing
it. For a refactor, run the same inputs through the old and new entry points.
Check values, errors and side effects, including what a failed call leaves for
the next call. Cover fresh and reused receivers when state survives a call.

For encoders, distinguish “the consumer can replay it” from “the bytes match”.
Check both when both matter. If order is unspecified for part of the output,
normalise only that part. Don't sort the whole result to make a test pass.

## Benchmarks with benchstat

For a first comparison, collect samples before and after the change:

```shell
go install golang.org/x/perf/cmd/benchstat@latest   # once, if missing

# Baseline, before changing code (or from a git worktree of the base branch).
go test -run '^$' -bench . -benchmem -count=6 ./pkg/foo > /tmp/before.txt

# After the change.
go test -run '^$' -bench . -benchmem -count=6 ./pkg/foo > /tmp/after.txt

benchstat /tmp/before.txt /tmp/after.txt
```

- Choose cases before measuring. Include the intended win, an early rejection
  and a late one. For example, if a shortcut assumes aligned keys, rename the
  last key after a large unchanged value. Time the failed attempt **and** the
  fallback. Exercise both sides of any cutoff and the cutoff itself.
- Use short runs to screen ideas. Confirm important results with at least six
  samples per side. With both versions available, alternate `-count=1` runs
  on the same inputs, appending to separate files. Record the Go version, CPU
  and build flags. A `~` means no significant difference was detected, not that
  the two versions are equivalent.
- `-bench` patterns are split on `/` per sub-benchmark level, so an alternation
  such as `A/(x|y)/n=1` may match nothing. Run separate patterns instead.
- Report time, B/op and allocs/op separately. Fewer allocations can cost more
  bytes. If scratch grows with input size, check what a small request retains
  after a large one; warm B/op doesn't measure that.
- Verify benchmark fixtures populate the default production fields. Leaving a
  default-on field empty hides its entire subsystem from both benchmarks and
  profiles.

To get a baseline after you have already edited code, build one from the base
commit without touching your working tree:

```shell
git worktree add /tmp/base HEAD
(cd /tmp/base && go test -run '^$' -bench . -benchmem -count=6 ./pkg/foo) > /tmp/before.txt
git worktree remove --force /tmp/base
```

Do not use `git stash` for this when there are new untracked files: they stay in
the tree and the base build fails or measures the wrong code.

## Escape analysis

```shell
go build -gcflags=-m ./pkg/foo 2>&1 | grep -E 'moved to heap|escapes to heap|func literal escapes'
```

Compare the output for the base and your change. Investigate new reports of
`moved to heap` or `func literal escapes` on the measured path. A closure may
escape in a standalone helper but not at an inlined call site. An `append` may
only allocate on growth. Confirm the effect at the call site with `-benchmem`
or `testing.AllocsPerRun`; compiler diagnostics aren't allocation counts.

## Inlining at the call site

Build the package containing the caller with the flags you actually ship:

```shell
go build -gcflags=-m=2 ./pkg/foo 2> /tmp/compiler.txt
grep -E 'can inline|cannot inline|inlining call to' /tmp/compiler.txt
```

`can inline` describes a function. `inlining call to` names a particular use;
check the file and line, especially for closures, iterator bodies and generic
helpers. Diagnostic wording and costs depend on the toolchain. If a profile
still shows a surprising cost, inspect the **caller** in the built binary:

```shell
go test -c -o /tmp/pkg.test ./pkg/foo
go tool objdump -s 'foo\.\(\*reader\)\.read$' /tmp/pkg.test
```

Substitute a caller that is linked into the binary. Check whether the call is
inside the loop or paid just once per run. A lower score or one fewer call is
not a result to ship: compare end-to-end time and allocations.

## Profiling

```shell
go test -run '^$' -bench 'BenchmarkHot$' -benchtime=3s \
  -cpuprofile /tmp/cpu.out -o /tmp/pkg.test ./pkg/foo
go tool pprof -top -nodecount=25 /tmp/pkg.test /tmp/cpu.out
go tool pprof -list 'pkg\.(\*T)\.method$' /tmp/pkg.test /tmp/cpu.out   # per line
```

When a refactor regresses, profile both versions with the same benchmark and
compare where time moved. Test one hypothesis at a time: change one thing,
measure, keep it or revert it. Do not combine `-cpuprofile` with
`-memprofilerate=1`: per-allocation stack sampling floods the CPU profile with
`runtime.profilealloc` and `tracebackPCs`. Run CPU and memory profiles
separately.

For a rejected optimisation, keep the smallest counterexample and the reason
it lost in the project's own notes. When revisiting it, state what changed in
the hypothesis and rerun the counterexample. Don't fit a cutoff to a fixture.

## Allocation tests

Lock in zero-allocation promises with a test, so a later refactor cannot silently
break them:

```go
func TestLookupDoesNotAllocate(t *testing.T) {
	var s Scratch
	ix := buildIndex(t)
	ix.Lookup(&s, input) // Warm the scratch buffers.
	if n := testing.AllocsPerRun(100, func() { ix.Lookup(&s, input) }); n != 0 {
		t.Fatalf("Lookup allocated %v times per call", n)
	}
}
```

- Do not call `t.Parallel()` in a test that calls `testing.AllocsPerRun`: the
  runtime panics because concurrent tests skew allocation counts.
- Never loosen a zero-allocation test to `n <= 1` or `n <= 3` to hide fixture
  noise (such as a growing in-memory slice or one-time scanner setup). Use a
  fixed/discard fixture and a `Reset` method so the test asserts strict `n == 0`.

## Measuring complexity

`gocyclo` and `gocognit` ship inside golangci-lint. Measure with a throwaway
config so the project's config is not changed. Run each linter separately:
golangci-lint keeps one issue per line by default, so two linters reporting the
same function hide each other.

For golangci-lint v1:

```yaml
# /tmp/cyclo.yml
linters:
  disable-all: true
  enable: [gocyclo]          # or [gocognit] in a second file
linters-settings:
  gocyclo:
    min-complexity: 1        # report every function
  gocognit:
    min-complexity: 1
issues:
  max-issues-per-linter: 0
  max-same-issues: 0
```

For golangci-lint v2, use `version: "2"`, `linters: {default: none, enable: [...],
settings: {...}}`. A v2-format file passed to v1 is silently ignored and reports
nothing, so check `golangci-lint version` first, or lower the threshold to 1 and
confirm functions are listed.

```shell
golangci-lint run -c /tmp/cyclo.yml --tests=false ./pkg/foo/... 2>&1 \
  | grep -oE 'complexity [0-9]+ of func `[^`]+`' | awk '{print $2, $5}' | sort -rn | head
```

If the project pins golangci-lint as a Go tool, use `go tool golangci-lint`.
Run the same command against a worktree of the base to report before and after.

## Pitfalls seen in practice

- **Range-over-func iterators** (`iter.Seq`, `iter.Seq2`) can inline into one
  caller but allocate in another. Compare a direct loop with the real consumer,
  including captured state, early exits and stacked iterators. Check both hits
  and misses on paths that promise zero allocations.
- **Splitting a hot accessor** into "fast check, else slow load" keeps the fast
  part small enough to inline. Merging everything into one function can push it
  over the inlining budget.
- **Extra calls** matter more in a per-element loop than once per request.
  Check where they occur before flattening the code.
- **`m[string(b)]`** with a `[]byte` key does not allocate for a lookup. Only
  inserting a new key allocates. Reuse the byte buffer for building keys.
- **`clear` on a slice of pointers** calls into the runtime; it is not free for a
  tiny slice, but a hand-written loop was not faster either. Measure before
  replacing idiomatic code.
- **Removing a deduplication mark** that only applied in a rare case, and applying
  it always, costs a store and load per check. Keep rare-case work in the rare case.
- **Cloning on the cold path** is fine; cloning per hot call is not.
- **Pooled cap-1 reply channels vs `sync.Cond.Broadcast`.** Embedding a cap-1
  `done chan struct{}` inside a `sync.Pool` submitter stays `0 allocs/op` in
  steady state, supports `select` on `ctx.Done()`, and avoids `Broadcast`
  thundering herds when many goroutines share a batch committer.
