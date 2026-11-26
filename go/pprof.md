# go/pprof

Go comes with it's own profiler under the `net/http/pprof` package.

Personally, I've used it on [cuckoo](https://github.com/kerudev/cuckoo), a cron
job visualizer made with raygui bindings.

It works by initializing an HTTP multiplexer (allows you to match a request
against patterns or routes) where you mount your endpoints. Then you can start
the server.

<!-- index-start -->
## Index

- [Samples](#samples)
  - [Graphics programming](#graphics-programming)
  - [Web dev](#web-dev)
- [How to use](#how-to-use)
- [References](#references)
<!-- index-end -->

## Samples

### Graphics programming

You need to import `net/http` and `net/http/pprof` to create the server:

```go
import (
	"net/http"
	"net/http/pprof"
)
```

I like to put the whole thing inside a function so I can easily call it and
make cleanup easier after I'm finished:

```go
func DebugServer() {
	// Create a separate mux for pprof
	debugMux := http.NewServeMux()

	// Register pprof handlers manually
	debugMux.HandleFunc("/debug/pprof/", pprof.Index)
	debugMux.HandleFunc("/debug/pprof/cmdline", pprof.Cmdline)
	debugMux.HandleFunc("/debug/pprof/profile", pprof.Profile)
	debugMux.HandleFunc("/debug/pprof/symbol", pprof.Symbol)
	debugMux.HandleFunc("/debug/pprof/trace", pprof.Trace)

	// Start debug server on a different port (not exposed publicly)
	go func() {
		log.Println("Debug server starting on :6060")
		log.Fatal(http.ListenAndServe("localhost:6060", debugMux))
	}()
}
```

`pprof.Index` already registers some generic profiles: `allocs`, `block`,
`goroutine`, `heap`, `mutex` and `threadcreate`.

You need to mount `cmdline`, `profile`, `symbol` and `trace` separately because
they use specific logic (will display `Unknown profile` if unmounted).

### Web dev

If you are using a web server, the sample changes a bit, as you need to run two
servers at the same time: the debug server and your main server.

That's where multiplexers come in handy.

```go
package main

import (
    "log"
    "net/http"
    "net/http/pprof"
)

func main() {
    // Create a separate mux for pprof
    debugMux := http.NewServeMux()

    // Register pprof handlers manually
    debugMux.HandleFunc("/debug/pprof/", pprof.Index)
    debugMux.HandleFunc("/debug/pprof/cmdline", pprof.Cmdline)
    debugMux.HandleFunc("/debug/pprof/profile", pprof.Profile)
    debugMux.HandleFunc("/debug/pprof/symbol", pprof.Symbol)
    debugMux.HandleFunc("/debug/pprof/trace", pprof.Trace)

    // Start debug server on a different port (not exposed publicly)
    go func() {
        log.Println("Debug server starting on :6060")
        log.Fatal(http.ListenAndServe("localhost:6060", debugMux))
    }()

    // Your main application server
    mainMux := http.NewServeMux()
    mainMux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        w.Write([]byte("Main application"))
    })

    log.Println("Main server starting on :8080")
    log.Fatal(http.ListenAndServe(":8080", mainMux))
}
```

## How to use

Call `DebugServer` where you desire to start the debug server. In my case, I
used to call it when the draw loop began.

You can also open another terminal and call pprof to see the profiling there
instead of your browser.

You can pass query params to the endpoints to generate profiling files.

I like to run this one:

```sh
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=10
```

Then a `pprof` session will start on your terminal. You can run commands there
to get insights about the generated file's data:

```sh
Saved profile in /path/to/pprof/pprof.package.samples.cpu.012.pb.gz
File: package
Build ID: fa176d02b42bc098c0d8eee5de94585023fa670b
Type: cpu
Time: 2026-11-29 12:31:13 CET
Duration: 10.12s, Total samples = 9.62s (95.06%)
Entering interactive mode (type "help" for commands, "o" for options)
(pprof) top
Showing nodes accounting for 8.90s, 92.52% of 9.62s total
Dropped 61 nodes (cum <= 0.05s)
Showing top 10 nodes out of 81
      flat  flat%   sum%        cum   cum%
     8.15s 84.72% 84.72%      8.88s 92.31%  runtime.cgocall
     0.13s  1.35% 86.07%      0.28s  2.91%  runtime.reentersyscall
     0.12s  1.25% 87.32%      0.23s  2.39%  runtime.casgstatus
     0.11s  1.14% 88.46%      0.42s  4.37%  runtime.exitsyscall
     0.10s  1.04% 89.50%      0.10s  1.04%  internal/runtime/atomic.(*Uint32).CompareAndSwap (inline)
     0.07s  0.73% 90.23%      0.07s  0.73%  internal/runtime/syscall.Syscall6
     0.06s  0.62% 90.85%      0.16s  1.66%  runtime.exitsyscallfast
     0.06s  0.62% 91.48%      0.06s  0.62%  runtime.wirep
     0.05s  0.52% 92.00%      0.18s  1.87%  runtime.cgoCheckArg
     0.05s  0.52% 92.52%      0.06s  0.62%  runtime.spanOf (inline)
```

## References

- Go Docs: https://pkg.go.dev/net/http/pprof
- HTTP Multiplexer: https://handwiki.org/wiki/HTTP_multiplexer
- pprof query params: https://pkg.go.dev/net/http/pprof#hdr-Parameters
- Tutorial: https://medium.com/@jhathnagoda/go-profiling-with-pprof-a-step-by-step-guide-a62323915cb0
- Tutorial: https://oneuptime.com/blog/post/2026-01-07-go-pprof-profiling/view
