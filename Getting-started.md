Welcome to the SteakLogger wiki!

Here's a quick example on using the Logger type:
```cs
using SteakLogger;

namespace Example
{
    class Program
    {
        static void Main()
        {
            let logger = scope Logger("MyLogger", .Trace);
            logger.Trace("Trace");
            logger.Debug("Debug");
            logger.Success("Success");
            logger.Warning("Warning");
            logger.Error("Error");
        }
    }
}
```

First, we create a logger variable with the name "MyLogger" and a minimum logging level of LogLevel.Trace.
Then we log a message with all the 5 log levels.