using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.OpenIdConnect;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authorization;

namespace BffProject.Api;

public static class AuthEndpoints
{
  public static void MapAuthEndpoints(this IEndpointRouteBuilder app, IConfiguration configuration)
  {
    app.MapGet("auth/login", async (HttpContext context) =>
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

    app.MapPost("auth/logout", [Authorize] async (HttpContext context) =>
    {
      await context.SignOutAsync(CookieAuthenticationDefaults.AuthenticationScheme);

      var tenantId = configuration.GetSection("AzureAd:TenantId");

      var logoutUrl = $"https://login.microsoftonline.com/{tenantId}/oauth2/v2.0/logout?post_logout_redirect_uri=http://localhost:4200";

      return Results.Ok(new { logoutUrl });
    });

    app.MapGet("auth/claims", [Authorize] async (HttpContext context) =>
    {
      var claimsDictionary = context.User.Claims.ToDictionary(c => c.Type, c => c.Value);

      var roles = context.User.Claims
        .Where(c => c.Type == "http://schemas.microsoft.com/ws/2008/06/identity/claims/role")
        .Select(c => c.Value)
        .ToList();

      var response = new
      {
        idTokenClaims = new
        {
          ctry = claimsDictionary.GetValueOrDefault("ctry"),
          name = claimsDictionary.GetValueOrDefault("name"),
          preferred_username = claimsDictionary.GetValueOrDefault("preferred_username"),
          roles,
          tenantId = claimsDictionary.GetValueOrDefault("http://schemas.microsoft.com/identity/claims/tenantid"),
        },
        name = claimsDictionary.GetValueOrDefault("name"),
        username = claimsDictionary.GetValueOrDefault("preferred_username")
      };

      await context.Response.WriteAsJsonAsync(response);
    });
  }
}
