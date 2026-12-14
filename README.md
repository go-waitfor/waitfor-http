# waitfor-http

[![Build](https://github.com/go-waitfor/waitfor-http/actions/workflows/build.yml/badge.svg)](https://github.com/go-waitfor/waitfor-http/actions/workflows/build.yml)
[![Go Report Card](https://goreportcard.com/badge/github.com/go-waitfor/waitfor-http)](https://goreportcard.com/report/github.com/go-waitfor/waitfor-http)
[![codecov](https://codecov.io/gh/go-waitfor/waitfor-http/branch/main/graph/badge.svg)](https://codecov.io/gh/go-waitfor/waitfor-http)

Wait for HTTP and HTTPS endpoints with [waitfor v2](https://github.com/go-waitfor/waitfor).

## Installation

Requires Go 1.26 or newer.

```sh
go get github.com/go-waitfor/waitfor-http/v2
```

When upgrading from v1, use the `/v2` import path for both packages and check
the error from `waitfor.New`. Retry intervals take `time.Duration` values.

## Wait for multiple endpoints

```go
package main

import (
	"context"
	"log"
	"time"

	waithttp "github.com/go-waitfor/waitfor-http/v2"
	"github.com/go-waitfor/waitfor/v2"
)

func main() {
	runner, err := waitfor.New(waithttp.Use())
	if err != nil {
		log.Fatal(err)
	}

	err = runner.Test(
		context.Background(),
		[]string{"http://localhost:8080/health", "https://api.example.com/status"},
		waitfor.WithAttempts(5),
		waitfor.WithInterval(500*time.Millisecond),
		waitfor.WithMaxElapsedTime(30*time.Second),
	)
	if err != nil {
		log.Fatal(err)
	}
}
```

## Readiness and errors

`waithttp.Use()` registers `http` and `https`. Each attempt sends a GET request
with the supplied context. Go's HTTP client follows redirects by default. A
final status from 200 through 399 means the endpoint is ready. Other status
codes and network errors cause the runner to retry within the configured limits.

The example allows five attempts per endpoint and gives the entire wait 30
seconds. Use `errors.Is(err, waitfor.ErrWait)` to identify readiness failures and
`errors.Is(err, context.DeadlineExceeded)` to detect a deadline. Use
`runner.Check` in place of `runner.Test` for per-endpoint results.

To perform one check directly, call `waithttp.New(u)` with a parsed
`*url.URL`, check the returned error and call `resource.Test(ctx)`. A nil URL
returns an error wrapping `waitfor.ErrInvalidArgument`.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.
