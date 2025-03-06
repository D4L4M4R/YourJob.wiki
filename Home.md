using Duende.Bff.Yarp;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.OpenIdConnect;

var builder = WebApplication.CreateBuilder(args);

//builder.Services.AddSpaYarp();

// Configurar YARP como proxy inverso
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));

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
        o.Cookie.SameSite = SameSiteMode.Strict;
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
        //options.Scope.Add("ALDUser");
        options.SaveTokens = true;
    });
}






var app = builder.Build();

app.UseCors("AllowAngular");

// Middleware de autenticación
//app.UseAuthentication();
app.UseBff();
//app.UseAuthorization();

// Habilitar gestión de sesión de usuario en el BFF
//app.MapBffManagementEndpoints();

app.MapReverseProxy();

//app.MapRemoteBffApiEndpoint("/bffApi", "http://localhost:8190/")
//    .RequireAccessToken();

// Configurar YARP para redirigir llamadas a la API
//app.UseRouting();


// Activar YARP como proxy inverso
app.UseSpaYarp();

app.Run();