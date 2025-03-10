Tengo el BFF con este Progrma.css:

using Duende.Bff.Yarp;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.OpenIdConnect;
using Microsoft.AspNetCore.Authorization;
using Microsoft.Identity.Web;
using Yarp.ReverseProxy.Transforms;

var builder = WebApplication.CreateBuilder(args);

//builder.Services.AddSpaYarp();

builder.Services.AddAuthentication(OpenIdConnectDefaults.AuthenticationScheme)
    .AddMicrosoftIdentityWebApp(builder.Configuration.GetSection("AzureAd"))
    .EnableTokenAcquisitionToCallDownstreamApi()
    .AddInMemoryTokenCaches();

/*
//Configurar autenticación con Cookies + OpenID Connect
var securitySettings = builder.Configuration.GetSection("SecuritySettings").Get<SecuritySettings>();

if (securitySettings != null)
{
  builder.Services.AddAuthentication(o =>
  {
    o.DefaultScheme = CookieAuthenticationDefaults.AuthenticationScheme;
    o.DefaultChallengeScheme = OpenIdConnectDefaults.AuthenticationScheme;
  })
  .AddCookie(o =>
  {
    o.Cookie.Name = "__Host-spa";
    o.Cookie.SameSite = SameSiteMode.Lax;
    o.Cookie.SecurePolicy = CookieSecurePolicy.Always;
    o.Events.OnRedirectToLogin = (context) =>
    {
      context.Response.StatusCode = StatusCodes.Status401Unauthorized;
      return Task.CompletedTask;
    };
  })
  .AddOpenIdConnect(options =>
  {
    options.Authority = securitySettings.Uri; // Servidor de autenticación
    options.ClientId = securitySettings.ClientId;
    options.ClientSecret = securitySettings.ClientSecret;
    options.ResponseType = "code";
    options.Scope.Add("openid");
    options.Scope.Add("profile");
    options.Scope.Add("email");
    options.Scope.Add("omega-api");
    //options.Scope.Add("ALDUser");
    options.SaveTokens = true;
    options.CallbackPath = "/signin-oidc";
    options.ResponseMode = "form_post";
    options.RequireHttpsMetadata = false;

    options.Events.OnRedirectToIdentityProvider = context =>
    {
      Console.WriteLine($"Intentando autenticar con redirectUri: {context.ProtocolMessage.RedirectUri}");
      return Task.CompletedTask;
    };
  });
}
*/

// Configurar YARP como proxy inverso
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"))
    .AddTransforms(transformBuilderContext =>
    {
      //transformBuilderContext.RequestTransforms.Add(new RequestHeaderValueTransform("Authorization", "Bearer {token}", append: false));
      transformBuilderContext.AddRequestTransform(async transformContext =>
      {
        var token = await transformContext.HttpContext.GetUserAccessTokenAsync();
        if (token != null && !string.IsNullOrEmpty(token.AccessToken))
        {
          transformContext.ProxyRequest.Headers.Authorization = new System.Net.Http.Headers.AuthenticationHeaderValue("Bearer", token.AccessToken);
        }
      });
    });

// Configurar Duende BFF con sesiones de servidor
builder.Services.AddBff(o => o.ManagementBasePath = "/bffApi")
    .AddServerSideSessions()
    .AddRemoteApis();

var allowedOrigins = builder.Configuration.GetSection("AllowedOrigins").Get<string[]>();

if (allowedOrigins != null)
{
    builder.Services.AddCors(options =>
    {
        options.AddPolicy("AllowAngular",
            policy =>
            {
                policy.WithOrigins(allowedOrigins)
                .AllowAnyHeader()
                .AllowAnyMethod()
                .AllowCredentials();
            });
    });
}



var app = builder.Build();

app.UseCors("AllowAngular");

// Middleware de autenticación
app.UseAuthentication();
//app.UseBff();
app.UseAuthorization();

// Habilitar gestión de sesión de usuario en el BFF
//app.MapBffManagementEndpoints();


//Endpoints de logado
app.MapGet("bff/login", async (HttpContext context) =>
{
    if (!context.User.Identity?.IsAuthenticated ?? false)
    {
        await context.ChallengeAsync(OpenIdConnectDefaults.AuthenticationScheme);
    }
    else
    {
        context.Response.Redirect("http://localhost:4200/");
    }
});

app.MapPost("bff/logout", [Authorize] async (HttpContext context) =>
{
    await context.SignOutAsync();
    context.Response.Redirect("/");
});

app.MapReverseProxy();

//Redirige a la api protegida
app.MapRemoteBffApiEndpoint("/bffApi", "http://localhost:8190/")
    .RequireAccessToken();

// Configurar YARP para redirigir llamadas a la API
//app.UseRouting();


// Activar YARP como proxy inverso
app.UseSpaYarp();

app.Run();


Y esta configuración:

{
  "AzureAd": {
    "Instance": "https://login.microsoftonline.com/",
    "TenantId": "757bdf2a-9fe4-43ea-b5c9-fdb554650622/",
    "ClientId": "3c9f8958-eb63-43ed-a4eb-a22476ac74b0",
    "ClientSecret": "tCV8Q~X1byflHgSIiU.zxx1xrjaIdas2NBzD0aUN",
    "CallbackPath": "/signin-oidc"
    //"SignedOutCallbackPath": "/signout-oidc"
  },
  "ReverseProxy": {
    "Routes": {
      "bffApi": {
        "ClusterId": "apiCluster",
        "Match": {
          "Path": "bffApi/{**catch-all}"
        },
        "Transforms": [
          {
            "PathRemovePrefix": "/bffApi"
          }
        ]
      }
    },
    "Clusters": {
      "apiCluster": {
        "Destinations": {
          "api": {
            "Address": "http://localhost:8190/"
          }
        }
      }
    }
  },
  "SecuritySettings": {
    "uri": "mi uri",
    "ClientId": "mi client id" 
    "ClientSecret": "mi client secret" 
    "grant_type": "client_credentials",
    "scope": "api.read"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedOrigins": [
    "http://localhost:4200"
  ],
  "AllowedHosts": "*"
}


Tengo este componente an Angular:

import { HttpClient } from '@angular/common/http';
import { Component } from '@angular/core';
import { Router, RouterOutlet } from '@angular/router';
import { catchError, Observable, throwError } from 'rxjs';
import { OwnerModel } from './model/ownerModel';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet],
  templateUrl: './app.component.html',
  styleUrl: './app.component.css'
})
export class AppComponent {
  title = 'BffOmegaClient';

  private bffPath: string = "https://localhost:7234/bff/";

  constructor(private http: HttpClient, private router: Router) {

  }

  login(): void {
    window.location.href = this.bffPath + "login";
  }

  logout(): void {
    this.http.post(this.bffPath + "logout", { withCredentials: true }).subscribe(() => {
      window.location.href = "/";
    });
  }

  getClaims() {

  }

  goToOwners(): void {
    this.router.navigate(['/owners']);
  }

  getOwners() {
    const owners = this.http.get<OwnerModel[]>('https://localhost:7234/bffApi/Owners/', { withCredentials: true }).pipe(
      catchError((err) => {
        console.log(err);
        return throwError(() => new Error(err));
      })
    );
    
    owners.subscribe((ows)=> {
      console.log(ows);
    });
  }
}


Cuando llamo al login llega sin problemas, crea la cookie y tiene los claims.
Pero cuando llamo a getOwners el BFF no redirige a la API.
El navegador me da estos errores:

Access to XMLHttpRequest at 'https://localhost:7234/bffApi/Owners/' from origin 'http://localhost:4200' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.
app.component.ts:43 
HttpErrorResponse {headers: _HttpHeaders, status: 0, statusText: 'Unknown Error', url: 'https://localhost:7234/bffApi/Owners/', ok: false, …}
error
: 
ProgressEvent {isTrusted: true, lengthComputable: false, loaded: 0, total: 0, type: 'error', …}
headers
: 
_HttpHeaders {headers: Map(0), normalizedNames: Map(0), lazyInit: undefined, lazyUpdate: null}
message
: 
"Http failure response for https://localhost:7234/bffApi/Owners/: 0 Unknown Error"
name
: 
"HttpErrorResponse"
ok
: 
false
status
: 
0
statusText
: 
"Unknown Error"
type
: 
undefined
url
: 
"https://localhost:7234/bffApi/Owners/"
[[Prototype]]
: 
HttpResponseBase
app.component.ts:48 
 
 GET https://localhost:7234/bffApi/Owners/ net::ERR_FAILED 500 (Internal Server Error)
getOwners	@	app.component.ts:48
AppComponent_Template_button_click_11_listener	@	app.component.html:200
Zone - HTMLButtonElement.addEventListener:click		
AppComponent_Template	@	app.component.html:200
Zone - Promise.then		
(anónimo)	@	main.ts:5
[NUEVO] Explicar errores de la consola con Copilot en Edge: haga clic 
 para explicar un error. Más información
No volver a mostrar
app.component.ts:48 
 ERROR Error: [object Object]
    at app.component.ts:44:33
Zone - XMLHttpRequest.addEventListener:error		
getOwners	@	app.component.ts:48
AppComponent_Template_button_click_11_listener	@	app.component.html:200
Zone - HTMLButtonElement.addEventListener:click		
AppComponent_Template	@	app.component.html:200
Zone - Promise.then		
(anónimo)	@	main.ts:5
