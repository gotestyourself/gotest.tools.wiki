(This page is a work in progress)

This page documents patterns that we have found to be generally useful when writing tests in Go.
These patterns are too small to be useful in a library. They are intended to be copied into the package where they are used.

## Run step

[testing.T.Run](https://pkg.go.dev/testing#T.Run) is often used for running independent test cases,
but it can also be useful for running multi-step test cases where each step must pass before running
the next.
The `runStep` function accomplishes this by wrapping `t.Run` and failing the parent test if the
subtest fails. Use it in place of `t.Run` for a multi-step test.


```go
// runStep runs fn as a subtest, and immediately fails the test if the subtest fails.
func runStep(t *testing.T, name string, fn func(t *testing.T)) {
    if !t.Run(name, fn) {
        t.FailNow()
    }
}
```

**Example**

```go
runStep(t, "create a resource", func(t *testing.T) {
    ...
})
runStep(t, "list resources includes the new resource", func(t *testing.T) {
    ...
})
runStep(t, "delete the resource", func(t *testing.T) {
    ...
})
runStep(t, "get a deleted resource returns an error", func(t *testing.T) {
    ...
})
```

## Test suites

## Table tests

## Run case

## Mocks, stubs, fakes, and test doubles

## Monkey patching shims