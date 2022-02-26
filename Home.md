```
import { ChangeDetectorRef, Component, HostListener, OnDestroy, OnInit } from "@angular/core";
import { ActivatedRouteSnapshot, ResolveEnd, Router } from "@angular/router";
import { ToasterConfig } from "angular2-toaster";
import { Subscription } from "rxjs";
import { filter } from "rxjs/operators";
import { AuthenticationService } from "./core/services/authentication.service";
import { BusyIndicatorService } from "./core/services/busy-indicator.service";
import { ExtranetRedirectService } from "./core/services/extranet-redirect.service";
import { IdleService } from "./core/services/idle.service";
import { MonitoringService } from "./core/services/monitoring.service";

@Component({
    selector: "app-dashboard",
    templateUrl: "./app.component.html",
    styleUrls: ["./app.component.css"]
})
export class AppComponent implements OnInit, OnDestroy {
    private idleLogoutSubscription = new Subscription();
    private routerSubscription = new Subscription();
    private busyIndicatorSubscription = new Subscription();
    isBusy = false;
    toasterConfig = new ToasterConfig({
        timeout: 10000,
        positionClass: "toast-top-center",
        tapToDismiss: true,
        animation: "fade",
        limit: 1
    });

    constructor(
        private authService: AuthenticationService,
        private extranetRedirectService: ExtranetRedirectService,
        private busyIndicatorService: BusyIndicatorService,
        private router: Router,
        private idleService: IdleService,
        private monitoringService: MonitoringService,
        private changeDetector: ChangeDetectorRef
    ) { }

    ngOnInit(): void {
        this.initialiseBusyIndicator();
        this.initialiseIdleLogout();
        this.initialiseRouteTracking();
    }

    ngOnDestroy(): void {
        this.idleLogoutSubscription.unsubscribe();
        this.busyIndicatorSubscription.unsubscribe();
        this.routerSubscription.unsubscribe();
    }

    @HostListener("window:keydown.Tab", ["$event"])
    handleKeyboardEvent(event: KeyboardEvent): void {
        if (!this.isBusy) {
            return;
        }

        event.preventDefault();
    }

    private initialiseRouteTracking(): void {
        this.routerSubscription = this.router.events
            .pipe(filter((event): event is ResolveEnd => event instanceof ResolveEnd))
            .subscribe((event) => {
                const activatedComponent = this.getActivatedComponent(event.state.root);
                if (activatedComponent) {
                    this.monitoringService.logPageView(activatedComponent.id, event.url);
                }
            });
    }

    private initialiseBusyIndicator(): void {
        this.busyIndicatorSubscription = this.busyIndicatorService.visibility
            .subscribe((value) => this.onBusyIndicatorVisibilityChange(value));
    }

    private initialiseIdleLogout(): void {
        this.idleLogoutSubscription = this.idleService.idle$.subscribe(s => {
            this.authService.logout();
            this.extranetRedirectService.redirectToLogin();
        });
    }

    private onBusyIndicatorVisibilityChange(value: boolean): void {
        this.isBusy = value;
        this.changeDetector.detectChanges();
    }

    private getActivatedComponent(snapshot: ActivatedRouteSnapshot): any {
        if (snapshot.firstChild) {
            return this.getActivatedComponent(snapshot.firstChild);
        }

        return snapshot.component;
    }
}
```