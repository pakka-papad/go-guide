# Avoid Embedding Types in Public Structs

[Type embedding] promotes the inner type's methods and adds a field named after
the type. Exported embedded types therefore expose a public field and implementation
details, constrain future changes, and obscure the outer type's documented API.

**Bad:** embed a concrete implementation in a public struct.

```go
type ConcreteList struct {
	*AbstractList
}
```

**Good:** use a named field and explicitly delegate only the intended methods.

```go
// ConcreteList is a list of entities.
type ConcreteList struct {
	list *AbstractList
}

// Add adds an entity to the list.
func (currentList *ConcreteList) Add(entity Entity) {
	currentList.list.Add(entity)
}

// Remove removes an entity from the list.
func (currentList *ConcreteList) Remove(entity Entity) {
	currentList.list.Remove(entity)
}
```

Here `AbstractList` supplies `Add(Entity)` and `Remove(Entity)`. Using an interface
offers more implementation flexibility, but embedding it still exposes that choice.

**Bad:** embed the interface in the public struct.

```go
type AbstractList interface {
	Add(Entity)
	Remove(Entity)
}

type ConcreteList struct {
	AbstractList
}
```

**Good:** keep the interface in a named field.

```go
type ConcreteList struct {
	list AbstractList
}
```

Delegate `Add` and `Remove` as in the concrete implementation example.

Both forms of embedding impose compatibility costs:

- Adding methods to an embedded interface breaks implementations.
- Removing methods from an embedded struct breaks callers using promoted methods.
- Removing or replacing the embedded type breaks the exposed field, even if its
  replacement satisfies the same interface.

Explicit delegation is usually worth the extra methods: it hides implementation
details, permits evolution, and shows the complete intended API in documentation.

[Type embedding]: https://go.dev/doc/effective_go#embedding
