Step 1: Setup and Installation


Step 2: Creating a basic REST API
Next, create a basic REST API using Echo. In this example, we will create a simple API that returns a message when we access the root endpoint.

```go
import (
	"net/http"

	"github.com/labstack/echo/v4"
)

func main() {
	e := echo.New()

	e.GET("/", func(c echo.Context) error {
		return c.String(http.StatusOK, "Hello, World!")
	})

	e.Logger.Fatal(e.Start(":8000"))
}
```
In this example, we created a new Echo instance and added a route for the root endpoint. The GET function takes a path and a handler function as arguments. The handler function is executed when the client requests the specified path.

We also added a logging function e.Logger.Fatal which logs any fatal errors and terminates the server.

Step 3: Adding Logging with Zap
Next, we will add logging to our API using the Zap logger. In this example, we will log any requests made to the API.

```go

import (
	"net/http"

	"github.com/labstack/echo/v4"
	"go.uber.org/zap"
)

func main() {
	logger, _ := zap.NewProduction()
	defer logger.Sync()

	e := echo.New()
	e.Logger = &ZapLogger{logger}

	e.GET("/", func(c echo.Context) error {
		return c.String(http.StatusOK, "Hello, World!")
	})

	e.Logger.Fatal(e.Start(":8000"))
}

type ZapLogger struct {
	logger *zap.Logger
}

func (l *ZapLogger) Printf(format string, args ...interface{}) {
	l.logger.Info(fmt.Sprintf(format, args...))
}
```
In this example, we first create a new Zap logger instance using zap.NewProduction(). We also created a custom logger that implements the Printf function to log messages.

Next, we set the Echo logger to our custom logger by assigning it to the Logger field.

Finally, we added a log message for any request made to the API using our custom logger.

Step 4: Implementing Graceful Shutdown
Finally, we will implement graceful shutdown for our API. This ensures that any pending requests are completed before the server is terminated.

```go
import (
	"context"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/labstack/echo/v4"
	"go.uber.org/zap"
)

func main() {
	logger, _ := zap.NewProduction()
	defer logger.Sync()

	e := echo.New()
	e.Logger = &ZapLogger{logger}

	e.GET("/", func(c echo.Context) error {
		return c.String(http.StatusOK, "Hello, World!")
	})

	go func() {
		if err := e.Start(":8000"); err != nil {
			e.Logger.Info("shutting down the server")
		}
	}()

	quit := make(chan os.Signal, 1)
	signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
	<-quit
	e.Logger.Info("server is shutting down")

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	if err := e.Shutdown(ctx); err != nil {
		e.Logger.Fatal(err)
	}
}
```