using Duende.Bff.Yarp;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.OpenIdConnect;
using Microsoft.Extensions.DependencyInjection;
using Yarp.ReverseProxy.Transforms;

var builder = WebApplication.CreateBuilder(args);

// Configurar YARP como proxy inverso
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"))
    .AddTransforms(builderContext =>
    {
        builderContext.AddRequestTransform(async transformContext =>
        {
            var token = await transformContext.HttpContext.GetUserAccessTokenAsync();
            if (!string.IsNullOrEmpty(token))
            {
                transformContext.ProxyRequest.Headers.Authorization = new System.Net.Http.Headers.AuthenticationHeaderValue("Bearer", token);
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

// Configurar autenticación con Cookies + OpenID Connect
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
        options.Authority = securitySettings.Uri;
        options.ClientId = securitySettings.ClientId;
        options.ClientSecret = securitySettings.ClientSecret;
        options.ResponseType = "code";
        options.SaveTokens = true;
    });
}

var app = builder.Build();

app.UseCors("AllowAngular");
app.UseBff();

// Redirigir todas las llamadas con autenticación
app.MapReverseProxy();

app.UseSpaYarp();
app.Run();
