```
import { Inject, Injectable } from "@angular/core";
import { ApplicationInsights, ICustomProperties, ITelemetryItem, SeverityLevel } from "@microsoft/applicationinsights-web";
import { WINDOW } from "../model/constants";
import { AuthenticationService } from "./authentication.service";
import { SettingsProviderService } from "./settings-provider.service";

@Injectable({
  providedIn: "root",
  deps: [SettingsProviderService]
})
export class MonitoringService {
  constructor(
    private appInsights: ApplicationInsights,
    private authService: AuthenticationService,
    private settingsProvider: SettingsProviderService,
    @Inject(WINDOW) private window: Window) {

    this.initilise();
  }

  logError(error: Error): void {
    this.appInsights.trackException({ exception: error });
  }

  logInfo(message: string): void {
    this.appInsights.trackTrace({ message: message, severityLevel: SeverityLevel.Information });
  }

  logPageView(componentId: string, url: string = this.window.location.pathname): void {
    this.appInsights.trackPageView({ name: componentId, uri: url });
  }

  logEvent(name: string, properties: any): void {
    properties.url = this.window.location.pathname;

    this.appInsights.trackEvent({ name, properties: properties });
  }

  private initilise(): void {
    this.appInsights.loadAppInsights();

    if (this.authService.getUserId()) {
      this.appInsights.setAuthenticatedUserContext(this.authService.getUserId());
    }

    this.appInsights.addTelemetryInitializer(envelope => this.addCustomProperties(envelope,
      {
        environment: this.settingsProvider.environment
      }));
  }

  private addCustomProperties(envelope: ITelemetryItem, data?: ICustomProperties): void {
    envelope.tags = envelope.tags || [];
    envelope.tags.push({ "ai.cloud.role": "AdviserDashboard.Web" });
    envelope.data = data;
  }
}
```