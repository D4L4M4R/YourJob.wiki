Por si te sirve de pista.

Antes hacía esto:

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
    o.Cookie.SameSite = SameSiteMode.Lax;
    o.Cookie.SecurePolicy = CookieSecurePolicy.Always;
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
    options.Scope.Add("openid");
    options.Scope.Add("profile");
    options.Scope.Add("email");
    options.Scope.Add("omega-api");
    //options.Scope.Add("ALDUser");
    options.SaveTokens = true;
    options.CallbackPath = "/signin-oidc";
    options.ResponseMode = "form_post";
    options.RequireHttpsMetadata = false;

    options.Events.OnRedirectToIdentityProvider = context =>
    {
      Console.WriteLine($"Intentando autenticar con redirectUri: {context.ProtocolMessage.RedirectUri}");
      return Task.CompletedTask;
    };
  });
}

Y ahora todo eso está comentado y lo he sustituido por esto:

builder.Services.AddAuthentication(OpenIdConnectDefaults.AuthenticationScheme)
    .AddMicrosoftIdentityWebApp(builder.Configuration.GetSection("AzureAd"))
    .EnableTokenAcquisitionToCallDownstreamApi()
    .AddInMemoryTokenCaches();