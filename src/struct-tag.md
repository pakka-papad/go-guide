# Use field tags in marshaled structs

Tag every field serialized by JSON, YAML, or another format with tag-based names.
Serialized names are an external contract; tags keep Go field renames from changing it:

```go
type Stock struct {
	Price int    `json:"price"`
	Name  string `json:"name"` // Can rename to Symbol without changing JSON.
}
```

For example, `json.Marshal(Stock{Price: 137, Name: "UBER"})` uses `price` and `name`
regardless of the Go field names. Without tags, renaming a field can break the contract.
