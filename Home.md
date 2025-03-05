Tengo esto en el program.cs del BFF:

using Duende.Bff.Yarp;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.OpenIdConnect;

var builder = WebApplication.CreateBuilder(args);

// Configurar YARP como proxy inverso
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));

// Configurar Duende BFF con sesiones de servidor
builder.Services.AddBff(o => o.ManagementBasePath = "/bffApi")
    .AddServerSideSessions()
    .AddRemoteApis();

var allowedOrigins = builder.Configuration.GetSection("AllowedOrigins").Get<string[]>();

if (allowedOrigins != null)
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

var app = builder.Build();

// Middleware de autenticación
//app.UseAuthentication();
app.UseBff();
//app.UseAuthorization();

// Habilitar gestión de sesión de usuario en el BFF
app.MapBffManagementEndpoints();
app.MapRemoteBffApiEndpoint("/bffApi", "http://localhost:8190/")
    .RequireAccessToken();

// Configurar YARP para redirigir llamadas a la API
app.UseRouting();


// Activar YARP como proxy inverso
app.UseSpaYarp();

app.Run();

Este es el appsettings.json:

{
  "ReverseProxy": {
    "Routes": {
      "bffApi": {
        "ClusterId": "apiCluster",
        "Match": {
          "Path": "bffApi/{**catch-all}"
        },
        "Transforms": [
          { "PathPrefix": "/bffApi" }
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
    "uri": "https://identityserver.com/connect/token",
    "client_id": "tu_cliente_id",
    "client_secret": "tu_cliente_secreto",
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


El BFF está corriendo en la dirección https://localhost:7234/

y quiero llamar al endpoint Owners de la api que está en http://localhost:8190/

Mi llamada desde Angular es:


  getOwners(): Observable<OwnerModel[] | EntityTrackerError>{

    return this.http.get<OwnerModel[]>("https://localhost:7234/bffApi/Owners/")
      .pipe(
        catchError(err => this.handleHttpError(err))
      );
  }
  
  
Pero el navegador me muestra estos mensajes:

Access to XMLHttpRequest at 'https://localhost:7234/bffApi/Owners/' from origin 'http://localhost:4200' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.

GET https://localhost:7234/bffApi/Owners/ net::ERR_FAILED 500 (Internal Server Error)