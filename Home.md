using Duende.Bff.Yarp;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.OpenIdConnect;

var builder = WebApplication.CreateBuilder(args);

// Configurar YARP como proxy inverso
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));

// Configurar Duende BFF con sesiones de servidor
builder.Services.AddBff(o => o.ManagementBasePath = "/account")
    .AddServerSideSessions()
    .AddRemoteApis();

// Configurar autenticación con Cookies + OpenID Connect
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
    options.Authority = "https://localhost:5001"; // Servidor de autenticación
    options.ClientId = "angular";
    options.ClientSecret = "49C1A7E1-0C79-4A89-A3D6-A37998FB86B0";
    options.ResponseType = "code";
    options.Scope.Add("globoapi");
    options.Scope.Add("offline_access");
    options.SaveTokens = true;
});

var app = builder.Build();

// Middleware de autenticación
app.UseAuthentication();
app.UseBff();
app.UseAuthorization();

// Habilitar gestión de sesión de usuario en el BFF
app.MapBffManagementEndpoints();

// Configurar YARP para redirigir llamadas a la API Owners
app.UseRouting();
app.UseEndpoints(endpoints =>
{
    // Redirección SIN autenticación
    endpoints.MapReverseProxy(proxyPipeline =>
    {
        proxyPipeline.Use(async (context, next) =>
        {
            if (context.Request.Path.StartsWithSegments("/owners/public"))
            {
                await next();
            }
        });
    });

    // Redirección CON autenticación
    endpoints.MapReverseProxy(proxyPipeline =>
    {
        proxyPipeline.UseBffApiEndpoint(); // Esto asegura que la autenticación se aplique
        proxyPipeline.Use(async (context, next) =>
        {
            if (context.Request.Path.StartsWithSegments("/owners/secure"))
            {
                await next();
            }
        });
    });
});

// Activar YARP como proxy inverso
app.UseSpaYarp();

app.Run();
