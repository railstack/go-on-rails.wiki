
## A keyset style pagination

What's a keyset pagination: [http://use-the-index-luke.com/no-offset](http://use-the-index-luke.com/no-offset).

## Usage

Take a model named `Post` as example. There will be a data type `PostPage` for pagination:

```go
type PostPage struct {
    WhereString string
    WhereParams []interface{}
    Order       map[string]string
    FirstId     int64
    LastId      int64
    PageNum     int
    PerPage     int
    TotalPages  int
    TotalItems  int64
}
```

And meanwhile there're three method `Current`, `Next` and `Previous`.

```go
// Current get the current page of PostPage object for pagination
func (_p *PostPage) Current() ([]Post, error)

// Current get the next page of PostPage object for pagination
func (_p *PostPage) Next() ([]Post, error)

// Current get the previous page of PostPage object for pagination 
func (_p *PostPage) Previous() ([]Post, error)

```