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

builder.Services.Configure<CookieAuthenticationOptions>(CookieAuthenticationDefaults.AuthenticationScheme, o =>
{
  o.Cookie.Name = "__Host-spa";
  o.Cookie.SameSite = SameSiteMode.Lax;
  o.Cookie.SecurePolicy = CookieSecurePolicy.Always;
  o.Events.OnRedirectToLogin = (context) =>
  {
    context.Response.StatusCode = StatusCodes.Status401Unauthorized;
    return Task.CompletedTask;
  };
});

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

app.UseAuthorization();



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

app.MapGet("/bff/getClaims", async (HttpContext context) =>
{
  if (!context.User.Identity?.IsAuthenticated ?? false)
  {
    context.Response.StatusCode = StatusCodes.Status401Unauthorized;
    await context.Response.WriteAsync("Usuario no autenticado");
    return;
  }

  var claims = context.User.Claims.Select(c => new { c.Type, c.Value }).ToList();
  await context.Response.WriteAsJsonAsync(claims);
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
