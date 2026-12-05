# Function Grouping and Ordering

Put type, constant, and variable definitions before functions. Group methods by
receiver and arrange functions in rough call order, with exported functions first
and plain utility helpers near the end. A constructor (`newXYZ` or `NewXYZ`) may
immediately follow its type, before its methods:

```go
type weightedItem struct {
	weights []int
}

func newWeightedItem() *weightedItem { return &weightedItem{} }

func (currentItem *weightedItem) Cost() int {
	return calcCost(currentItem.weights)
}

func (currentItem *weightedItem) Stop() { /* ... */ }

func calcCost(weights []int) int { /* ... */ return 0 }
```
