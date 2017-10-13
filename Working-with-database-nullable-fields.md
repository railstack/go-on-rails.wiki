Rails is easy with database nullable fields, it return a nil if the field is NULL. It's idomatic and transparent for developers.

But Go is a typed language, if you set a struct attribute as `string`, then you can't evaluate it as `nil`. Here's is a post for the situation: [working-with-db-nulls](http://pliutau.com/working-with-db-nulls/).

I hope go-on-rails can work with the nullable fields like Rails does, so I searched the web and found the `COALESCE`, a function available in most popular databases, here is the spark of inspiration: https://github.com/go-sql-driver/mysql/issues/34#issuecomment-158391340.
