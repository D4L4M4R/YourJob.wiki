    app.MapPost("auth/logout", [Authorize] async (HttpContext context) =>
    {
      await context.SignOutAsync(CookieAuthenticationDefaults.AuthenticationScheme);

      var tenantId = builder.Configuration.GetSection("AzureAd:TenantId");

      var logoutUrl = $"https://login.microsoftonline.com/{tenantId}/oauth2/v2.0/logout?post_logout_redirect_uri=http://localhost:4200";

      return Results.Ok(new { logoutUrl });
    });