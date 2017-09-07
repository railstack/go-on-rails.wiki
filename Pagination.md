
## A keyset style pagination

<a href="http://use-the-index-luke.com/no-offset">
  <img src="http://use-the-index-luke.com/img/no-offset.q200.png" alt="100% offset-free" align="right" width="106" height="106">
</a>

What's a keyset pagination: [http://use-the-index-luke.com/no-offset](http://use-the-index-luke.com/no-offset).

## Basic Usage

Take a model named `Post` as an example. A data type `PostPage` will be generated for paginating:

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

And meanwhile generated three methods `Current`, `Next` and `Previous`:

```go
// Current get the current page of PostPage object for pagination
func (_p *PostPage) Current() ([]Post, error)

// Current get the next page of PostPage object for pagination
func (_p *PostPage) Next() ([]Post, error)

// Current get the previous page of PostPage object for pagination 
func (_p *PostPage) Previous() ([]Post, error)

```

You can init a `PostPage` at first:

```go
pp := &PostPage{Order: map[string]string{"id": "desc"}, PerPage: 5}
```
Then get the first page:

```go
ps, err := pp.Current()
```
Then next page:

```go
ps, err = pp.Next()
```

Or back to previous page:

```go
ps, err = pp.Previous()
```

Show the current page number:

```go
fmt.Println(pp.PageNum)
```

Show total pages and total count:

```go
fmt.Println(pp.TotalPages)
fmt.Println(pp.TotalItems)
```

## Add a where clause

You can add a where clause with parameters as a filter when init a `PostPage` object:

```go
pp := &PostPage{
WhereString: "title LIKE ? AND hits > ?", 
WhereParams: []interface{}{"%go-on-rails%", 200}, 
Order: map[string]string{"id": "desc"}, 
PerPage: 5}
```
Here the `WhereString` is a ? binding with `WhereParams` correspondingly.
