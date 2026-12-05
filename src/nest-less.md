# Reduce Nesting

Handle errors and special cases first with early returns or `continue`, leaving
the normal path less nested:

```go
for _, entry := range data {
	if entry.status != 1 {
		log.Printf("Invalid entry: %v", entry)
		continue
	}
	entry = process(entry)
	if callError := entry.Call(); callError != nil {
		return callError
	}
	entry.Send()
}
```
