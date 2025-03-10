[Source Code](https://github.com/beaver-auv/ezauv/blob/main/ezauv/utils/logger.py)
```python
from ezauv.utils import Logger, LogLevel
```
ezauv adds a logger class to help save data in both tethered and untethered tests. It's not very complex, but it's extremely helpful to have it as a debugging tool.

A logger can be created by instantiating the `Logger(console: bool, file: bool)` class. It takes two parameters, console and file, which respectively set whether it should send its logs to the console (through `print`) and/or to a file to be read later.

# Logging

### Log Level
ezauv adds the enum class LogLevel to denote the importance of the logged message; higher-level messages get some special surrounding characters to make them easier to see, and the level is also displayed on the side. The levels are
```python
LogLevel.INFO,
LogLevel.WARNING,
LogLevel.DEBUG,
LogLevel.ERROR # surrounded by newlines, to separate it from the rest of the logs
```

### Log Method
To log a string using the logger, the method 
```python
log(message: str, level: LogLevel = LogLevel.INFO, source: str = " GENERAL ", info: bool = True)
```
should be called. The only required value is `message`, a string value to be printed to the log, but there are three more optional parameters:

`level`: a LogLevel denoting the level of this message, default LogLevel.INFO

`source`: a string to show the source of this message. By default it is "GENERAL", but if being run from some specific part of the code (eg. a specific sensor or task) it can be helpful to show where the message came from

`info`: a boolean, by default True, to decide whether the message should be logged alongside all the additional info, including the source, level, and timestamp

The whole string will then be logged to, depending on the parameters set when instantiating the object, the console and/or a file. The file, if set to exist, is located at logs/(the current timestamp).

## Sourced Loggers
When logging, you might find that some parts of the code consistently need to call `log()` with the same source, but you don't want to pass the logger around constantly or have to write the name of the source over and over again. To compensate for that, running the method `create_sourced_logger(source: str)` will return a function `sourced_log(message, level = LogLevel.INFO)` which will log to that logger with the given source.

# Ending the Logger (important!)
When finished with the logger, you should **ALWAYS** call `logger.end()`. This closes the filestream, and makes sure the last message or two get sent out of the buffer and into the file. Python will likely close it automatically, but it's definitely better to be safe than sorry.