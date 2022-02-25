Welcome to the angular-app-insights-demo wiki!


  const config: IConfig & IConfiguration = {
    instrumentationKey: settingsProvider.appInsightsKey,
    disableTelemetry: settingsProvider.appInsightsKey === "",
    enableCorsCorrelation: true
  };

  // send telemetry immediately for dev environment
  if (settingsProvider.environment === "Local-VM") {
    config.maxBatchInterval = 0;
    config.maxBatchSizeInBytes = 0;
    config.loggingLevelConsole = 2; // log internal app insights errors to console
  }

  return new ApplicationInsights({
    config: config
  });