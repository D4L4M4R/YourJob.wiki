var client = _factory.WithWebHostBuilder(builder =>
{
    builder.ConfigureTestServices(services =>
    {
        services.AddScoped<ICampaignService, CampaignService>();
        services.AddScoped<ICampaignCosmosDBServices, CampaignCosmosDBServices>();
    });

    builder.Configure(app =>
    {
        // Añadimos un middleware válido
        app.Use(async (context, next) =>
        {
            var claims = new List<Claim>
            {
                new Claim("name", "TestUser"), // La claim que el controlador espera
                new Claim(ClaimTypes.Name, "TestUser"),
                new Claim(ClaimTypes.Role, "Admin")
            };

            var identity = new ClaimsIdentity(claims, "mock");
            context.User = new ClaimsPrincipal(identity);

            await next(); // Esto evita el error CS1593
        });
    });
}).CreateClient();
