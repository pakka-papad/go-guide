# Reduce Nesting

Code should reduce nesting where possible by handling error cases/special
conditions first and returning early or continuing the loop. Reduce the amount
of code that is nested multiple levels.

<table>
<thead><tr><th>Bad</th><th>Good</th></tr></thead>
<tbody>
<tr><td>

```go
for _, entry := range data {
	if entry.status == 1 {
		entry = process(entry)
		if callError := entry.Call(); callError == nil {
			entry.Send()
		} else {
			return callError
		}
	} else {
		log.Printf("Invalid v: %v", entry)
	}
}
```

</td><td>

```go
for _, entry := range data {
	if entry.status != 1 {
		log.Printf("Invalid v: %v", entry)
		continue
	}

	entry = process(entry)
	if callError := entry.Call(); callError != nil {
		return callError
	}
	entry.Send()
}
```

</td></tr>
</tbody></table>
