public class FakeAuthHandler : AuthenticationHandler<AuthenticationSchemeOptions>
{
    public FakeAuthHandler(IOptionsMonitor<AuthenticationSchemeOptions> options, ILoggerFactory logger, UrlEncoder encoder, ISystemClock clock)
        : base(options, logger, encoder, clock) { }

    protected override Task<AuthenticateResult> HandleAuthenticateAsync()
    {
        var claims = new[]
        {
            new Claim("name", "TestUser"),
            new Claim(ClaimTypes.Name, "TestUser"),
            new Claim(ClaimTypes.Role, "Admin"),
        };

        var identity = new ClaimsIdentity(claims, "Fake");
        var principal = new ClaimsPrincipal(identity);
        var ticket = new AuthenticationTicket(principal, "Fake");

        return Task.FromResult(AuthenticateResult.Success(ticket));
    }
}


var client = _factory.WithWebHostBuilder(builder =>
{
    builder.ConfigureTestServices(services =>
    {
        services.AddScoped<ICampaignService, CampaignService>();
        services.AddScoped<ICampaignCosmosDBServices, CampaignCosmosDBServices>();

        // Sobrescribimos el esquema de autenticación
        services.AddAuthentication("Fake")
                .AddScheme<AuthenticationSchemeOptions, FakeAuthHandler>("Fake", options => { });

        services.PostConfigureAll<AuthenticationOptions>(options =>
        {
            options.DefaultAuthenticateScheme = "Fake";
            options.DefaultChallengeScheme = "Fake";
        });
    });
}).CreateClient();
