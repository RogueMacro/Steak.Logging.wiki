Welcome to the SteakLogger wiki!

Here's a quick example on using the Logger type:
```cs
using Steak.Logging;

namespace Example
{
    class Program
    {
        static void Main()
        {
            let logger = scope ConsoleLogger("MyLogger", .Trace);
            logger.Trace("Trace");
            logger.Info("Info");
            logger.Warning("Warning");
            logger.Error("Error");
            logger.Success("Success");
        }
    }
}
```

First, we create a [`ConsoleLogger`](/Loggers) with the name "MyLogger" and a minimum logging level of [`LogLevel.Trace`](/LogLevel).
Then we log 5 messages with all the 5 log levels.