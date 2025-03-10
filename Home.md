Severity	Code	Description	Project	File	Line	Suppression State
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.OpenIdConnect;
using Microsoft.Identity.Web;
using Yarp.ReverseProxy.Transforms;

var builder = WebApplication.CreateBuilder(args);

// 1️⃣ Configurar Autenticación con Azure AD
builder.Services.AddAuthentication(OpenIdConnectDefaults.AuthenticationScheme)
    .AddMicrosoftIdentityWebApp(builder.Configuration.GetSection("AzureAd"))
    .EnableTokenAcquisitionToCallDownstreamApi()
    .AddInMemoryTokenCaches();

// 2️⃣ Configurar Cookies para Mantener la Sesión del Usuario
builder.Services.Configure<CookieAuthenticationOptions>(CookieAuthenticationDefaults.AuthenticationScheme, options =>
{
    options.Cookie.Name = "__Host-spa";
    options.Cookie.SameSite = SameSiteMode.None; // 🔥 Permitir cookies en Angular
    options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
    options.Cookie.HttpOnly = true;
    options.ExpireTimeSpan = TimeSpan.FromMinutes(60);
    options.SlidingExpiration = true;
});

// 3️⃣ Configurar YARP para Redirigir las Llamadas a la API Final
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"))
    .AddTransforms(transformBuilderContext =>
    {
        transformBuilderContext.AddRequestTransform(async transformContext =>
        {
            var token = await transformContext.HttpContext.GetUserAccessTokenAsync();
            if (!string.IsNullOrEmpty(token?.AccessToken))
            {
                transformContext.ProxyRequest.Headers.Authorization = new System.Net.Http.Headers.AuthenticationHeaderValue("Bearer", token.AccessToken);
            }
        });
    });

// 4️⃣ Configurar CORS para Angular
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

// 5️⃣ Middleware de Autenticación y Autorización
app.UseAuthentication();
app.UseAuthorization();

// 6️⃣ Endpoints de Login y Logout
app.MapGet("/login", async (HttpContext context) =>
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

app.MapPost("/logout", async (HttpContext context) =>
{
    await context.SignOutAsync();
    context.Response.Redirect("/");
});

// 7️⃣ Endpoint para Obtener Claims del Usuario
app.MapGet("/getClaims", [Authorize] async (HttpContext context) =>
{
    var claims = context.User.Claims.Select(c => new { c.Type, c.Value }).ToList();
    await context.Response.WriteAsJsonAsync(claims);
});

// 8️⃣ Redirigir a la API Final
app.MapReverseProxy();

app.Run();

