var client = _factory.WithWebHostBuilder(builder =>
{
    builder.Configure(app =>
    {
        app.Use(async (context, next) =>
        {
            var claims = new List<Claim>
            {
                new Claim("name", "TestUser"),
                new Claim(ClaimTypes.Name, "TestUser")
            };
            var identity = new ClaimsIdentity(claims, "mock");
            context.User = new ClaimsPrincipal(identity);
            await next.Invoke();
        });
    });
    builder.ConfigureTestServices(services =>
    {
        services.AddScoped<ICampaignService, CampaignService>();
        services.AddScoped<ICampaignCosmosDBServices, CampaignCosmosDBServices>();
    });
}).CreateClient();
