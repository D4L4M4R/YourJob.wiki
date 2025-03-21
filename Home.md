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



builder.Services.AddCors(options =>
{
  options.AddDefaultPolicy(b =>
  {
    b.WithOrigins(allowedOrigins).AllowAnyHeader().AllowAnyMethod().AllowCredentials();
  });
});

app.UseCors();

44389
4200