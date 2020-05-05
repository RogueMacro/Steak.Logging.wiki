`SteakLogger.SteakLogger` is a static class containing information about how logging will be done.

Properties:
    - `Format`: The universal format for loggers (Default = "[%t] %n: %m"\n
    - `TraceColor`: The color of `LogLevel.Trace` logs (Default = ConsoleColor.White)<br>
    - `DebugColor`: The color of `LogLevel.Debug` logs (Default = ConsoleColor.Cyan)
    - `InfoColor`: The color of `LogLevel.Info` logs (Default = ConsoleColor.Green)
    - `WarningColor`: The color of `LogLevel.Warning` logs (Default = ConsoleColor.Yellow)
    - `ErrorColor`: The color of `LogLevel.Error` logs (Default = ConsoleColor.Red)