el app.component.ts antes tenía esto:

import { Component, Inject, OnInit, importProvidersFrom } from "@angular/core";
import { MSAL_GUARD_CONFIG, MsalBroadcastService, MsalGuardConfiguration, MsalService } from "@azure/msal-angular";
import { AuthenticationResult, InteractionStatus, InteractionType, PopupRequest, RedirectRequest,EventMessage, EventType } from '@azure/msal-browser';
import { Subject, Subscription, filter, takeUntil } from "rxjs";
import { IdTokenClaims } from '@azure/msal-common';
import { ProfileType } from "./core/profile";
import { AuthService } from "./core/auth.service";
import { PolicyTypes } from "./core/common";
import { Menu, Option, OptionMenu } from "./shared/menu-option/option";
import { ActivatedRoute, Event, NavigationCancel, NavigationEnd, NavigationError, NavigationStart, Route, Router } from "@angular/router";
import { LoaderService } from "./loader/loader.service";
import { NavigatorService } from "./core/navigator.service";

type AppIdTokenClaims = IdTokenClaims & {
  ctry?: string,
}

@Component({
  selector: 'pm-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})

export class AppComponent implements OnInit {
  menu! : Menu;
  subPrevUrl : Subscription | undefined;
  pageTitle = 'Omega Angular Console';
  profileType:ProfileType | undefined;
  // isLoggedIn = false;
  isIframe = false;
  loginDisplay = false;
  private readonly _destroying$ = new Subject<void>();
  routeSubscription:Subscription | undefined;
  constructor( 
    @Inject(MSAL_GUARD_CONFIG) private msalGuardConfig: MsalGuardConfiguration,
  private authMsalService: MsalService,
  private msalBroadcastService: MsalBroadcastService,
  protected authService :AuthService,
  private router:Router, private route:ActivatedRoute, protected loaderService: LoaderService) { 
    
  }
  ngOnInit() {  

    this.menu = this.initializeMenu();
    this.ForceLogin();
    this.isIframe = window !== window.parent && !window.opener; // Remove this line to use Angular Universal
    this.setLoginDisplay();

    this.authMsalService.instance.enableAccountStorageEvents(); // Optional - This will enable ACCOUNT_ADDED and ACCOUNT_REMOVED events emitted when a user logs in or out of another tab or window
    this.msalBroadcastService.msalSubject$
      .pipe(
        filter((msg: EventMessage) => msg.eventType === EventType.ACCOUNT_ADDED || msg.eventType === EventType.ACCOUNT_REMOVED),
      )
      .subscribe((result: EventMessage) => {
        if (this.authMsalService.instance.getAllAccounts().length === 0) {
          window.location.pathname = "/";
        } else {
          this.setLoginDisplay();
        }
      });


    this.isIframe = window !== window.parent && !window.opener;

    this.msalBroadcastService.inProgress$
      .pipe(
        filter((status: InteractionStatus) => status === InteractionStatus.None),
        takeUntil(this._destroying$)
      )
      .subscribe(() => {
        this.setLoginDisplay();
      });   
  }    
  private ForceLogin() {
    const accounts = this.authMsalService.instance.getAllAccounts();
    if (accounts === null || !accounts || accounts.length===0) {
      this.login();
    }
    else {
      this.setLoginDisplay();
    }
  }

  login() {
    if (this.msalGuardConfig.interactionType === InteractionType.Popup) {
      this.loginPopup();
    } else {
      this.loginRedirect();
    }   
  }
  loginRedirect() {
    if (this.msalGuardConfig.authRequest) {
      this.authMsalService.loginRedirect({ ...this.msalGuardConfig.authRequest } as RedirectRequest).subscribe(() => {
        this.setLoginDisplay();
      });
    } else {
      this.authMsalService.loginRedirect().subscribe(() => {
        this.setLoginDisplay();
      });
    }
  }

  loginPopup() {
    if (this.msalGuardConfig.authRequest){
      this.authMsalService.loginPopup({...this.msalGuardConfig.authRequest} as PopupRequest)
        .subscribe((response: AuthenticationResult) => {
          this.authMsalService.instance.setActiveAccount(response.account);
          this.authService.resetProfile(response.account);
          //To show login info again
          this.setLoginDisplay();
        });
      } else {
        this.authMsalService.loginPopup()
          .subscribe((response: AuthenticationResult) => {
            this.authMsalService.instance.setActiveAccount(response.account);
            this.authService.resetProfile(response.account);
            //To show login info again
            this.setLoginDisplay();
      });
    }
  }
  logout() {
    if (this.msalGuardConfig.interactionType === InteractionType.Popup) {
      this.authMsalService.logoutPopup({
        postLogoutRedirectUri: "/",
        mainWindowRedirectUri: "/"
      }).subscribe(() => {
        this.authService.resetProfile(null);
        console.log('logout popup');
      })
    } else {
      this.authMsalService.logoutRedirect({
        postLogoutRedirectUri: "/",
      }).subscribe(() => {
        this.authService.resetProfile(null);
        console.log('logout redirect');
      });
    }    
  }
  ngOnDestroy(): void {
    this._destroying$.next(undefined);
    this._destroying$.complete();
    if(this.routeSubscription)
      this.routeSubscription.unsubscribe();
    if(this.subPrevUrl)
      this.subPrevUrl.unsubscribe();
  }
  isAdmin():boolean {
    return this.authService.isAdmin();
  }
  authorize(policy:PolicyTypes) : boolean
  {
    return this.authService.authorize(policy);
  }
  onLogoClick($event: MouseEvent) {
      this.router.navigate(['/']);
  }
  private setLoginDisplay() {
    this.profileType = {
      ...this.authService.userProfile
    };   
    this.loginDisplay = this.profileType!==undefined;    
  }
  private initializeMenu(): Menu {
    let options: OptionMenu[] = [
        new OptionMenu([
          new Option("Campaigns Scoreboard","/scoreboard",PolicyTypes.ALDUser),
          new Option("Campaigns Searcher","/campaigns",PolicyTypes.ALDUser),
          new Option("Car Searcher","/carSearcher",PolicyTypes.ALDUser),
          // new Option("Campaign Parents (in progress)","/",PolicyTypes.GlobalAdmin),
          new Option("Submissions","/submissions",PolicyTypes.GlobalAdmin),
          new Option("Flat Files","/flatFiles",PolicyTypes.GlobalAdmin),
          new Option("Flex Batch Service ","/flexBatch",PolicyTypes.ALDFlex),
          new Option("Orders Searcher","/orders",PolicyTypes.ALDUser, true),
          new Option("Orders Summary","/orders/summary",PolicyTypes.ALDUser),
          new Option("Orders Cancellations Summary","/orders/cancellationsSummary",PolicyTypes.ALDUser),
          new Option("Reservations","/reservations",PolicyTypes.ALDUser, true),
          new Option("Bulk Jobs","/searchBulkjobs",PolicyTypes.SpecialOffersManagement, true),
          new Option("Create Job","/bulkjobs",PolicyTypes.SpecialOffersManagement, true),
          new Option("Advantage Codes Management","/specialOffersWizard",PolicyTypes.SpecialOffersManagement,true),
          new Option("Advantage Codes Searcher","/advantageCodesSearcher",PolicyTypes.SpecialOffersManagement),
          new Option("Advantage Codes","/advantageCodes",PolicyTypes.SpecialOffersManagement),
          ],
          "Campaigns",[PolicyTypes.ALDUser,PolicyTypes.ALDFlex]),
        new OptionMenu([
          // new Option("Report Customer service (in progress)", "/", PolicyTypes.ALDUser),
          new Option("Stock Report", "/stockReport", PolicyTypes.ALDUser)],
          "Reports", [PolicyTypes.ALDUser, PolicyTypes.ALDFlex]),
          
        new OptionMenu([  
          new Option("Owners","/owners"),
          new Option("Marketplace Delegations","/marketplaceDelegations")],
          "Owners",[PolicyTypes.GlobalAdmin]),

        // new OptionMenu([
        //   new Option("Transactions (in progress)","/"),
        //   new Option("Billings (in progress)","/")],
        //   "AmazonPay",[PolicyTypes.GlobalAdmin]),

        new OptionMenu([
          new Option("Emails","/emails",PolicyTypes.GlobalAdmin),
          new Option("Service Bus Messages","/busMessages",PolicyTypes.GlobalAdmin),
          new Option("Landing FAQs","/landingFaqs",PolicyTypes.GlobalAdmin),
          new Option("Landing Resources","/resources",PolicyTypes.GlobalAdmin),
          new Option("Master Data Management","/masterDataManagement",PolicyTypes.ALDMasterData),
          new Option("Logs Omega","/logs",PolicyTypes.GlobalAdmin),
          // new Option("Logs Reservation Function (in progress)","/",PolicyTypes.GlobalAdmin),
          new Option("Logs Errors","/logErrors",PolicyTypes.ALDLogger),
          new Option("Logs Campaign Validation","/logCampaign",PolicyTypes.Spain_Validations)],
          "Backlog",[PolicyTypes.ALDLoggerAccess]),

        new OptionMenu([
          new Option("Partners","/partners", PolicyTypes.GlobalAdmin),
          new Option("Partner Creation","/partners/0/edit", PolicyTypes.GlobalAdmin),
          new Option("Operation Error","/operationError")],
          "Partners",[PolicyTypes.ALDPartnerLogger]),
    ];
    return new Menu(options);
  }  
}

y ahora tiene esto:

import { Component, OnInit } from "@angular/core";
import { Subject, Subscription } from "rxjs";
import { IdTokenClaims } from '@azure/msal-common';
import { ProfileType } from "./core/profile";
import { PolicyTypes } from "./core/common";
import { Menu, Option, OptionMenu } from "./shared/menu-option/option";
import { ActivatedRoute, Router } from "@angular/router";
import { LoaderService } from "./loader/loader.service";
import { AuthBffService } from "./core/auth.bff.service";

type AppIdTokenClaims = IdTokenClaims & {
  ctry?: string,
}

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
    //@Inject(MSAL_GUARD_CONFIG) private msalGuardConfig: MsalGuardConfiguration,
    //private authMsalService: MsalService,
    //private msalBroadcastService: MsalBroadcastService,
    protected authBffService: AuthBffService,
    private router: Router, private route: ActivatedRoute, protected loaderService: LoaderService) {

  }
  ngOnInit() {

    this.menu = this.initializeMenu();
    //this.ForceLogin();

    this.authBffService.loadClaims().subscribe({
      next: () => {
        if (!this.authBffService.isAuthenticated()) {
          this.login();
        }
      },
      error: () => {
        this.login();
      }
    });
  

    this.isIframe = window !== window.parent && !window.opener; // Remove this line to use Angular Universal
    this.setLoginDisplay();

    //this.authMsalService.instance.enableAccountStorageEvents(); // Optional - This will enable ACCOUNT_ADDED and ACCOUNT_REMOVED events emitted when a user logs in or out of another tab or window
    // this.msalBroadcastService.msalSubject$
    //   .pipe(
    //     filter((msg: EventMessage) => msg.eventType === EventType.ACCOUNT_ADDED || msg.eventType === EventType.ACCOUNT_REMOVED),
    //   )
    //   .subscribe((result: EventMessage) => {
    //     if (this.authMsalService.instance.getAllAccounts().length === 0) {
    //       window.location.pathname = "/";
    //     } else {
    //       this.setLoginDisplay();
    //     }
    //   });


    this.isIframe = window !== window.parent && !window.opener;



    // this.msalBroadcastService.inProgress$
    //   .pipe(
    //     filter((status: InteractionStatus) => status === InteractionStatus.None),
    //     takeUntil(this._destroying$)
    //   )
    //   .subscribe(() => {
    //     this.setLoginDisplay();
    //   });   
  }
  // private ForceLogin() {
  //   const accounts = this.authMsalService.instance.getAllAccounts();
  //   if (accounts === null || !accounts || accounts.length===0) {
  //     this.login();
  //   }
  //   else {
  //     this.setLoginDisplay();
  //   }
  // }

  login() {
    // if (this.msalGuardConfig.interactionType === InteractionType.Popup) {
    //   this.loginPopup();
    // } else {
    //   this.loginRedirect();
    // }   
    this.authBffService.login();
  }

  logout() {
    this.authBffService.logout();
  }

  // loginRedirect() {
  //   if (this.msalGuardConfig.authRequest) {
  //     this.authMsalService.loginRedirect({ ...this.msalGuardConfig.authRequest } as RedirectRequest).subscribe(() => {
  //       this.setLoginDisplay();
  //     });
  //   } else {
  //     this.authMsalService.loginRedirect().subscribe(() => {
  //       this.setLoginDisplay();
  //     });
  //   }
  // }

  // loginPopup() {
  //   if (this.msalGuardConfig.authRequest){
  //     this.authMsalService.loginPopup({...this.msalGuardConfig.authRequest} as PopupRequest)
  //       .subscribe((response: AuthenticationResult) => {
  //         this.authMsalService.instance.setActiveAccount(response.account);
  //         this.authService.resetProfile(response.account);
  //         //To show login info again
  //         this.setLoginDisplay();
  //       });
  //     } else {
  //       this.authMsalService.loginPopup()
  //         .subscribe((response: AuthenticationResult) => {
  //           this.authMsalService.instance.setActiveAccount(response.account);
  //           this.authService.resetProfile(response.account);
  //           //To show login info again
  //           this.setLoginDisplay();
  //     });
  //   }
  // }

  // logout() {
  //   if (this.msalGuardConfig.interactionType === InteractionType.Popup) {
  //     this.authMsalService.logoutPopup({
  //       postLogoutRedirectUri: "/",
  //       mainWindowRedirectUri: "/"
  //     }).subscribe(() => {
  //       this.authService.resetProfile(null);
  //       console.log('logout popup');
  //     })
  //   } else {
  //     this.authMsalService.logoutRedirect({
  //       postLogoutRedirectUri: "/",
  //     }).subscribe(() => {
  //       this.authService.resetProfile(null);
  //       console.log('logout redirect');
  //     });
  //   }    
  // }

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

