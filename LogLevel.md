`LogLevel` is an enum specifying a log level. This can be (in order lowest to highest): `Trace`, `Info`, `Warning`, `Error`, `Success`. `LogLevel` is used when logging, and will use different colors for different log levels. The minimum log level is set through `Logger.MinimumLevel`. The logger will not log anything below the minimum log level. The colors for the different log levels can be set in `Log.TraceColor` etc.

```cs
enum LogLevel
{
    case Trace;
    case Debug;
    case Warning;
    case Error;
    case Success;
    case Default = Info;
}
```