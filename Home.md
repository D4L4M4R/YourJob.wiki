import { Component, OnInit } from "@angular/core";
import { Subject, Subscription } from "rxjs";
import { ProfileType } from "./core/profile";
import { PolicyTypes } from "./core/common";
import { Menu, Option, OptionMenu } from "./shared/menu-option/option";
import { ActivatedRoute, Router } from "@angular/router";
import { LoaderService } from "./loader/loader.service";
import { AuthService } from "./core/auth.service";

@Component({
  selector: 'pm-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})

export class AppComponent implements OnInit {
  menu!: Menu;
  subPrevUrl: Subscription | undefined;
  pageTitle = 'Omega Angular Console';
  profileType: ProfileType | undefined;
  // isLoggedIn = false;
  isIframe = false;
  loginDisplay = false;
  private readonly _destroying$ = new Subject<void>();
  routeSubscription: Subscription | undefined;
  constructor(
    protected authBffService: AuthService,
    private router: Router, private route: ActivatedRoute, protected loaderService: LoaderService) {

  }
  ngOnInit() {
    this.menu = this.initializeMenu();

    this.authBffService.loadClaims().subscribe({
      next: (claims) => {
        if (claims === undefined) {
          this.login();
        }

        this.setLoginDisplay();
      },
      error: () => {
        this.login();
      }
    });

    this.isIframe = window !== window.parent && !window.opener; // Remove this line to use Angular Universal

    this.isIframe = window !== window.parent && !window.opener;
  }

  login() {
    this.authBffService.login();
  }

  logout() {
    this.authBffService.logout();
    this.authBffService.resetProfile();
  }

  ngOnDestroy(): void {
    this._destroying$.next(undefined);
    this._destroying$.complete();
    if (this.routeSubscription)
      this.routeSubscription.unsubscribe();
    if (this.subPrevUrl)
      this.subPrevUrl.unsubscribe();
  }

  isAdmin(): boolean {
    return this.authBffService.isAdmin();
  }

  authorize(policy: PolicyTypes): boolean {
    return this.authBffService.authorize(policy);
  }

  onLogoClick($event: MouseEvent) {
    this.router.navigate(['/']);
  }

  private setLoginDisplay() {
    this.profileType = {
      ...this.authBffService.userProfile
    };
    this.loginDisplay = this.profileType !== undefined;
  }

  private initializeMenu(): Menu {
    let options: OptionMenu[] = [
      new OptionMenu([
        new Option("Campaigns Scoreboard", "/scoreboard", PolicyTypes.ALDUser),
        new Option("Campaigns Searcher", "/campaigns", PolicyTypes.ALDUser),
        new Option("Car Searcher", "/carSearcher", PolicyTypes.ALDUser),
        // new Option("Campaign Parents (in progress)","/",PolicyTypes.GlobalAdmin),
        new Option("Submissions", "/submissions", PolicyTypes.GlobalAdmin),
        new Option("Flat Files", "/flatFiles", PolicyTypes.GlobalAdmin),
        new Option("Flex Batch Service ", "/flexBatch", PolicyTypes.ALDFlex),
        new Option("Orders Searcher", "/orders", PolicyTypes.ALDUser, true),
        new Option("Orders Summary", "/orders/summary", PolicyTypes.ALDUser),
        new Option("Orders Cancellations Summary", "/orders/cancellationsSummary", PolicyTypes.ALDUser),
        new Option("Reservations", "/reservations", PolicyTypes.ALDUser, true),
        new Option("Bulk Jobs", "/searchBulkjobs", PolicyTypes.SpecialOffersManagement, true),
        new Option("Create Job", "/bulkjobs", PolicyTypes.SpecialOffersManagement, true),
        new Option("Advantage Codes Management", "/specialOffersWizard", PolicyTypes.SpecialOffersManagement, true),
        new Option("Advantage Codes Searcher", "/advantageCodesSearcher", PolicyTypes.SpecialOffersManagement),
        new Option("Advantage Codes", "/advantageCodes", PolicyTypes.SpecialOffersManagement),
      ],
        "Campaigns", [PolicyTypes.ALDUser, PolicyTypes.ALDFlex]),
      new OptionMenu([
        // new Option("Report Customer service (in progress)", "/", PolicyTypes.ALDUser),
        new Option("Stock Report", "/stockReport", PolicyTypes.ALDUser)],
        "Reports", [PolicyTypes.ALDUser, PolicyTypes.ALDFlex]),

      new OptionMenu([
        new Option("Owners", "/owners"),
        new Option("Marketplace Delegations", "/marketplaceDelegations")],
        "Owners", [PolicyTypes.GlobalAdmin]),

      // new OptionMenu([
      //   new Option("Transactions (in progress)","/"),
      //   new Option("Billings (in progress)","/")],
      //   "AmazonPay",[PolicyTypes.GlobalAdmin]),

      new OptionMenu([
        new Option("Emails", "/emails", PolicyTypes.GlobalAdmin),
        new Option("Service Bus Messages", "/busMessages", PolicyTypes.GlobalAdmin),
        new Option("Landing FAQs", "/landingFaqs", PolicyTypes.GlobalAdmin),
        new Option("Landing Resources", "/resources", PolicyTypes.GlobalAdmin),
        new Option("Master Data Management", "/masterDataManagement", PolicyTypes.ALDMasterData),
        new Option("Logs Omega", "/logs", PolicyTypes.GlobalAdmin),
        // new Option("Logs Reservation Function (in progress)","/",PolicyTypes.GlobalAdmin),
        new Option("Logs Errors", "/logErrors", PolicyTypes.ALDLogger),
        new Option("Logs Campaign Validation", "/logCampaign", PolicyTypes.Spain_Validations)],
        "Backlog", [PolicyTypes.ALDLoggerAccess]),

      new OptionMenu([
        new Option("Partners", "/partners", PolicyTypes.GlobalAdmin),
        new Option("Partner Creation", "/partners/0/edit", PolicyTypes.GlobalAdmin),
        new Option("Operation Error", "/operationError")],
        "Partners", [PolicyTypes.ALDPartnerLogger]),
    ];
    return new Menu(options);
  }
}

