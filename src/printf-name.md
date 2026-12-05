# Naming Printf-style Functions

Prefer predefined [Printf-family] names so `go vet` checks format strings by default.
Otherwise, end the name in `f` (`Wrapf`, not `Wrap`) and configure checking if needed:

```shell
go vet -printfuncs=wrapf,statusf
```

Names supplied to `-printfuncs` must end in `f`. See [go vet: Printf family check].

[Printf-family]: https://pkg.go.dev/cmd/vet#hdr-Printf_family
[go vet: Printf family check]: https://kuzminva.wordpress.com/2017/11/07/go-vet-printf-family-check/
