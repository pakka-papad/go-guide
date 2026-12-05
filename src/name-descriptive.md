# Use Descriptive Names and Avoid Shadowing

Name locals, parameters, fields, receivers, and test cases for their purpose:
`directoryPath`, `recordOffset`, `previousEntry`, `currentStore`, `testCase`.
Familiar names such as `ctx` for a context and `t` for `*testing.T` are fine when
their meaning is clear.
If a name becomes unwieldy, shorten it and comment on the meaning left implicit.

## Avoid Variable Shadowing

Do not reuse an outer variable's name in a nested scope, including receivers,
parameters, named results, and package-level values. Give distinct values and
operations distinct names.

**Bad:** the short declaration inside `if` shadows the outer error.

```go
record, err := readRecord()
if err != nil {
	return err
}
if err := validateRecord(record); err != nil {
	return err
}
```

**Good:** name errors after their operations.

```go
currentRecord, recordReadError := readRecord()
if recordReadError != nil {
	return recordReadError
}
if validationError := validateRecord(currentRecord); validationError != nil {
	return validationError
}
```

Reducing scope does not justify shadowing; see [Reduce Scope of Variables](var-scope.md)
and [Error Naming](error-name.md).
