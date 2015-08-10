```
usage: Main
 -e,--emit              Emit events for testing purposes (false)
 -h,--help              Show help.
 -l,--log-level <arg>   Log level: trace, debug, info, warn, or error
                        (warn)
 -m,--log-mbs <arg>     Log rollover MB trigger (5)
 -p,--port <arg>        TCP port to listen on for WebSocket connections
                        (8887)
```

The server options are pretty self-explanatory, I hope. The defaults are in parentheses. A few comments.

### -emit
The events that are output when this flag is set come once a second. The event names are "Ad", "Search" and "Click". Connect with a client that asks for all messages and attributes and you can see the details.

### -l and -m
Most of the logging is hard-coded. It logs into the current directory with a rolling file appender. By default at log level WARN and 5MB files before rollover. You can change these with the flags.

