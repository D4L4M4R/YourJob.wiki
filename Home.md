Este es mi Progrma.cs

using BffProject.Api;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.OpenIdConnect;
using Microsoft.Identity.Web;

var builder = WebApplication.CreateBuilder(args);

var allowedOrigins = builder.Configuration.GetSection("AllowedOrigins").Get<string[]>();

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
    .AddTransforms<CustomTransformProvider>();

var app = builder.Build();

app.UseCors();
app.UseAuthentication();
app.UseAuthorization();

app.MapAuthEndpoints(builder.Configuration);

app.MapReverseProxy();
app.UseSpaYarp();
app.Run();


Y este es el customtransformprovider:


using Microsoft.Identity.Web;
using Yarp.ReverseProxy.Transforms.Builder;
using Yarp.ReverseProxy.Transforms;

namespace BffProject.Api;

internal class CustomTransformProvider : ITransformProvider
{
  public void Apply(TransformBuilderContext c)
  {
    c.RequestTransforms.Add(new CustomRequestTransform());
  }

  public void ValidateCluster(TransformClusterValidationContext context)
  {

  }

  public void ValidateRoute(TransformRouteValidationContext context)
  {
  }
}
public class CustomRequestTransform : RequestTransform
{
  public override async ValueTask ApplyAsync(RequestTransformContext context)
  {
    var tokenAcq = context.HttpContext.RequestServices.GetRequiredService<ITokenAcquisition>();
    try
    {
      var accessToken = await tokenAcq.GetAccessTokenForUserAsync(new[] { "openId", "profile", "email", "api://3c9f8958-eb63-43ed-a4eb-a22476ac74b0/omega_console_api" });
      context.ProxyRequest.Headers.Authorization = new System.Net.Http.Headers.AuthenticationHeaderValue("Bearer", accessToken);
    }
    catch (MicrosoftIdentityWebChallengeUserException)
    {
      context.HttpContext.Response.Redirect("http://localhost:5200/login");
    }
  }
}
