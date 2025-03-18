using BffProject.Api;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.OpenIdConnect;
using Microsoft.Identity.Web;
using System.Diagnostics;

var builder = WebApplication.CreateBuilder(args);

var allowedOrigins = builder.Configuration.GetSection("AllowedOrigins").Get<string[]>();

//var reverseProxyConfig = builder.Configuration.GetSection("ReverseProxy");

//var reverseProxyChildrenConfig = builder.Configuration.GetSection("ReverseProxy:Routes").GetChildren();
//foreach (var item in reverseProxyChildrenConfig)
//{
//  Debug.WriteLine($"Configuración de YARP: {item.Key} => {item.Value}");
//}

builder.Services.AddAuthentication(OpenIdConnectDefaults.AuthenticationScheme)
  .AddMicrosoftIdentityWebApp(builder.Configuration.GetSection("AzureAd"))
  .EnableTokenAcquisitionToCallDownstreamApi(["openid", "profile", "email", "api://3c9f8958-eb63-43ed-a4eb-a22476ac74b0/omega_console_api"])
  .AddInMemoryTokenCaches();

builder.Services.Configure<CookieAuthenticationOptions>(CookieAuthenticationDefaults.AuthenticationScheme, o =>
{
  o.Cookie.Name = "__Host-spa";
  o.Cookie.SameSite = SameSiteMode.None;
  o.Cookie.SecurePolicy = CookieSecurePolicy.Always;
  o.SlidingExpiration = true;
  o.Events.OnRedirectToLogin = (context) =>
  {
    context.Response.StatusCode = StatusCodes.Status401Unauthorized;
    return Task.CompletedTask;
  };
});

builder.Services.AddAuthorization();

builder.Services.AddDistributedMemoryCache();

builder.Services.AddCors(options =>
{
  options.AddDefaultPolicy(b =>
  {
    b.WithOrigins(allowedOrigins).AllowAnyHeader().AllowAnyMethod().AllowCredentials();
  });
});

builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"))
    //.LoadFromConfig(builder.Configuration.GetSection("ReverseProxyPartners"))
    //.LoadFromConfig(builder.Configuration.GetSection("ReverseProxyOmega"))
    //.LoadFromConfig(builder.Configuration.GetSection("ReverseProxySpecialOffers"))
    //.LoadFromConfig(builder.Configuration.GetSection("ReverseProxyConsoleAPI"))
    .AddTransforms<CustomTransformProvider>();

var app = builder.Build();

app.UseCors();
app.UseAuthentication();
app.UseAuthorization();

app.MapAuthEndpoints(builder.Configuration);

app.MapReverseProxy();
app.UseSpaYarp();
app.Run();
