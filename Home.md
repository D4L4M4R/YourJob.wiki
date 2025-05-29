var client = _factory.WithWebHostBuilder(builder =>
{
    builder.ConfigureTestServices(services =>
    {
        services.AddScoped<ICampaignService, CampaignService>();
        services.AddScoped<ICampaignCosmosDBServices, CampaignCosmosDBServices>();
    });

    builder.Configure(app =>
    {
        app.Use((context, next) =>
        {
            var claims = new List<Claim>
            {
                new Claim("name", "TestUser"),
                new Claim(ClaimTypes.Name, "TestUser"),
                new Claim(ClaimTypes.Role, "Admin")
            };
            var identity = new ClaimsIdentity(claims, "mock");
            context.User = new ClaimsPrincipal(identity);

            return next(context); // ESTA LÍNEA es CLAVE
        });
    });
}).CreateClient();
