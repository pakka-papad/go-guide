# Use Descriptive Names and Avoid Shadowing

Choose names that clearly convey purpose at their use sites.
Prefer names such as `directoryPath`, `recordOffset`, and `previousEntry`.
Apply this to parameters, fields, receivers, and test cases as well as local variables.
For example, use `currentStore` for a store receiver and `testCase` for a test case.
Familiar Go names such as `ctx` for a context and `t` for `*testing.T` are fine
when their meaning is already clear.

If a name becomes too long or convoluted, simplify it and add a comment explaining
the meaning that the shorter name leaves implicit.

## Avoid Variable Shadowing

Do not reuse an outer variable's name in a nested scope.
Use distinct names for different values and operations instead of relying on scope
to distinguish them.
This includes receivers, parameters, named results, and package-level values.

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
record, err := readRecord()
if err != nil {
	return err
}
if err := validateRecord(record); err != nil {
	return err
}
```

</td><td>

```go
currentRecord, recordReadError := readRecord()
if recordReadError != nil {
	return recordReadError
}
if validationError := validateRecord(currentRecord); validationError != nil {
	return validationError
}
```

</td></tr>
</tbody></table>

Reducing variable scope does not justify shadowing.
See [Reduce Scope of Variables](var-scope.md) and [Error Naming](error-name.md).
