LogLevel is a enum specifying a log level. This can be (in other lowest to highest): `Trace`, `Debug`, `Info`, `Warning`, `Error`, `Off`. `LogLevel` is used when logging, and will use different colors for different log levels. `LogLevel` is also used `Logger.MinimumLevel` which is specifying the minimum log level for the logger. The logger will no log anything below the minimum log level. 

Implementation:
```cs
enum LogLevel
{
    case Trace;
    case Debug;
    case Success;
    case Warning;
    case Error;
    case Off;
}
```