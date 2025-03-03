import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { HTTP_INTERCEPTORS, provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { AppComponent } from './app.component';
import { FormsModule } from '@angular/forms';
import { ReactiveFormsModule } from '@angular/forms';
import { AppRoutingModule } from './app-routing.module';
import { HomeComponent } from './home/home.component';
import { UnauthorizedComponent } from './home/unauthorized.component';
import { MatDialogModule } from '@angular/material/dialog';
import { RouterModule } from '@angular/router';
import { MatSelectModule } from "@angular/material/select";
import { MatFormFieldModule } from "@angular/material/form-field";
import { MAT_DATE_LOCALE } from '@angular/material/core';
import { MSAL_GUARD_CONFIG, MSAL_INSTANCE, MSAL_INTERCEPTOR_CONFIG, MsalBroadcastService, MsalGuard, MsalGuardConfiguration, MsalInterceptor, MsalInterceptorConfiguration, MsalModule, MsalRedirectComponent, MsalService } from "@azure/msal-angular";
import { BrowserCacheLocation, IPublicClientApplication, InteractionType, LogLevel, PublicClientApplication } from '@azure/msal-browser';
import { MenuOptionComponent } from './shared/menu-option/menu-option.component';
import { MatAutocompleteModule } from '@angular/material/autocomplete';
import { CarMarketplaceModule } from './shared/carMarketplace/carMarketplace.module';
import { environment } from 'src/environments/environment';
import { MatProgressBarModule} from '@angular/material/progress-bar';
import { MatProgressSpinnerModule} from '@angular/material/progress-spinner';
import { LoaderInterceptor } from './loader/loader.interceptor';
import { SubscriptionInterceptor } from './core/subscription.interceptor';
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
import { NotFoundComponent } from './home/not-found/not-found.component';
import { NgChartsModule } from 'ng2-charts';
import { NavigatorService } from './core/navigator.service';
import { AdminHomeModule } from './admin-home/admin-home.module';
import { ErrorsCounterComponent } from './admin-home/errors-counter/errors-counter.component';
import { BreadcrumbComponent } from './shared/breadcrumb/breadcrumb.component';
import { MatInputModule } from '@angular/material/input';

const GRAPH_ENDPOINT = 'https://graph.microsoft.com/v1.0/me/';
let redirectUri = environment.redirectUrl??'http://localhost:4200/';
const isIE =
  window.navigator.userAgent.indexOf("MSIE ") > -1 ||
  window.navigator.userAgent.indexOf("Trident/") > -1;

  export function loggerCallback(logLevel: LogLevel, message: string) {
    console.log(message);
  }
  
  export function MSALInstanceFactory(): IPublicClientApplication {
    return new PublicClientApplication({
      auth: {
        clientId: `${environment.appIdUri}`,
        authority: 'https://login.microsoftonline.com/757bdf2a-9fe4-43ea-b5c9-fdb554650622/',        
        redirectUri: '/'
      },
      cache: {
        cacheLocation: BrowserCacheLocation.LocalStorage,
        storeAuthStateInCookie: isIE, // set to true for IE 11
      },
      system: {
        allowNativeBroker:false,// Disables native brokering support
        loggerOptions: {
          loggerCallback,
          logLevel: LogLevel.Error,
          piiLoggingEnabled: false,
        },
      },
    });
  }
  
  export function MSALInterceptorConfigFactory(): MsalInterceptorConfiguration {
    const protectedResourceMap = new Map<string, Array<string>>();
    protectedResourceMap.set(GRAPH_ENDPOINT, ['user.read', 'openId','profile','email']);
    protectedResourceMap.set(`${environment.omegaConsoleAPIUrl}`, [`api://${environment.appIdUri}/${environment.apiExposed}`]);
    protectedResourceMap.set(`${environment.uriOmega}`, [`api://${environment.appIdUri}/${environment.apiExposed}`]);
    protectedResourceMap.set(`${environment.uriPartner}`, [`api://${environment.appIdUri}/omega_partner_api`]);
    protectedResourceMap.set(`${environment.uriSpecialOffers}`,  [`api://${environment.appIdUri}/${environment.apiExposed}`]);
    protectedResourceMap.set(`${environment.uriLanding}`,  [`api://${environment.appIdUri}/${environment.apiExposed}`]);
  
    return {
      interactionType: InteractionType.Redirect,
      protectedResourceMap,
    };
  }
  
  export function MSALGuardConfigFactory(): MsalGuardConfiguration {
    return {
      interactionType: InteractionType.Redirect,
      authRequest: {
        scopes: ['user.read', 'openId','profile','email',`api://${environment.appIdUri}/${environment.apiExposed}`],
      },
      loginFailedRoute: '/not-found'
    };
  }
  
@NgModule({ declarations: [
        AppComponent,
        HomeComponent,
        MenuOptionComponent,
        UnauthorizedComponent,
        NotFoundComponent,
        ErrorsCounterComponent,
        BreadcrumbComponent,
    ],
    bootstrap: [AppComponent, MsalRedirectComponent], imports: [BrowserModule,
        MsalModule,
        FormsModule,
        ReactiveFormsModule,
        AppRoutingModule,
        MatDialogModule,
        RouterModule,
        BrowserAnimationsModule,
        MatSelectModule,
        MatInputModule,
        MatFormFieldModule,
        MatAutocompleteModule,
        MatProgressBarModule,
        MatProgressSpinnerModule,
        NgChartsModule,
        AdminHomeModule,
        CarMarketplaceModule], providers: [
        { provide: MAT_DATE_LOCALE, useValue: 'en-US' },
        { provide: HTTP_INTERCEPTORS, useClass: SubscriptionInterceptor, multi: true },
        { provide: HTTP_INTERCEPTORS, useClass: LoaderInterceptor, multi: true },
        {
            provide: HTTP_INTERCEPTORS,
            useClass: MsalInterceptor,
            multi: true,
        },
        {
            provide: MSAL_INSTANCE,
            useFactory: MSALInstanceFactory,
        },
        {
            provide: MSAL_GUARD_CONFIG,
            useFactory: MSALGuardConfigFactory,
        },
        {
            provide: MSAL_INTERCEPTOR_CONFIG,
            useFactory: MSALInterceptorConfigFactory,
        },
        MsalService,
        MsalGuard,
        NavigatorService,
        MsalBroadcastService,
        provideHttpClient(withInterceptorsFromDi())
    ] })
export class AppModule { }
