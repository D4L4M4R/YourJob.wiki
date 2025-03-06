using Duende.Bff.Yarp;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.OpenIdConnect;
using Yarp.ReverseProxy.Transforms;

var builder = WebApplication.CreateBuilder(args);

//builder.Services.AddSpaYarp();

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
        options.Scope.Add("ALDUser");
        options.SaveTokens = true;
        //options.CallbackPath = "/signin-oidc";
        options.RequireHttpsMetadata = false;

        options.Events.OnRedirectToIdentityProvider = context =>
        {
            Console.WriteLine($"Intentando autenticar con redirectUri: {context.ProtocolMessage.RedirectUri}");
            return Task.CompletedTask;
        };
    });
}


var app = builder.Build();

app.UseCors("AllowAngular");

// Middleware de autenticación
app.UseAuthentication();
app.UseBff();
app.UseAuthorization();

// Habilitar gestión de sesión de usuario en el BFF
app.MapBffManagementEndpoints();


//Endpoints de logado
app.MapGet("bff/login", async (HttpContext context) =>
{
    if (!context.User.Identity?.IsAuthenticated ?? false)
    {
        await context.ChallengeAsync(OpenIdConnectDefaults.AuthenticationScheme);
    }
    else
    {
        context.Response.Redirect("/");
    }
});

app.MapPost("bff/logout", async (HttpContext context) =>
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
