# Use `var` for Zero Value Structs

Use `var user User` rather than `user := User{}` when no fields are specified.
This distinguishes zero values from populated structs, consistent with
[map initialization](map-init.md) and [empty slice declarations].

[empty slice declarations]: https://go.dev/wiki/CodeReviewComments#declaring-empty-slices
