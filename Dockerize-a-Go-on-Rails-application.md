One of Golang's smart features is its app could be compiled as a single executable binary. That's convenient for release and deployment. 

But we can't compile the assets like stylesheet, javascript and images into this binary by a common `go build`. Of course there're [some solutions](https://github.com/jteeuwen/go-bindata) indeed, but I don't take it an idiomatic way, and sometimes it's not fit well with some framework like [Gin](https://github.com/gin-gonic/gin).

In fact Docker is very nice solution for Golang web app release and deployment. So go-on-rails will generate a Dockerfile at meanwhile when generating the application. You can find a `Dockerfile` in the `go_app` folder.

### Build a Docker image

Now just run `make image` will build a docker image for the generated Golang app.

The docker image names after a format like `USER/IMAGE:TAG`, you can pass the values as arguments to `make image` command, like:

```bash
make image USER=goonr IMAGE=nice_app TAG=1.2.0
```

Your system username and other default values(`IMAGE=myapp` and `TAG=latest`) will be used if you omit them.

Of course, you can run `docker build` command by yourself instead of the `make image`.

### Database connection in Docker

go-on-rails use the same database configuration with its Rails app defined in the `config/database.yml`. 