### Добавить например файловый аппендер в рантайме
```java
public void setLogLevel(String logParameters) {

    Map<String, Level> parameters = null;
    try {
      parameters = parseParameters(logParameters);
    } catch (InvalidPropertiesFormatException e) {
      log.error("Set log level aborted, {}", e.getMessage());
      return;
    }

    for (Entry<String, Level> stringLevelEntry : parameters.entrySet()) {
      changeLogLevel(stringLevelEntry.getKey(), stringLevelEntry.getValue());
    }
  }

private void changeLogLevel(String loggerName, Level logLevel) {
    LoggerContext context = (LoggerContext) LogManager.getContext(false);
    Configuration conf = context.getConfiguration();

    boolean loggerFound = false;

    // change all loggers
    for (LoggerConfig lc : conf.getLoggers().values()) {
      if (lc.getName().equalsIgnoreCase(loggerName)) {
        lc.setLevel(logLevel);
        loggerFound = true;
      }
    }

    //if logger not found
    if (!loggerFound) {
      addNewLogger(conf, loggerName, logLevel);
    }

    context.updateLoggers(conf);
  }

private void addNewLogger(Configuration conf, String loggerName, Level level) {

    final String pattern = "[%d] %p %C{1.} [%t]  %msg%n";
    final String appenderType = "Console";

    Layout layout = PatternLayout.newBuilder()
        .withPattern(pattern)
        .withConfiguration(conf)
        .build();
    Appender appender = ConsoleAppender.createDefaultAppenderForLayout(layout);
    appender.start();
    conf.addAppender(appender);

    AppenderRef ref = AppenderRef.createAppenderRef(appenderType, null, null);
    AppenderRef[] refs = new AppenderRef[]{ref};

    LoggerConfig loggerConfig = LoggerConfig
        .createLogger(false, level, loggerName, "true", refs, null, conf, null);

    loggerConfig.addAppender(appender, null, null);
    conf.addLogger(loggerName, loggerConfig);
  }
```

