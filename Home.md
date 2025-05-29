builder.Configure(app =>
{
    app.Use(async (context, next) =>
    {
        var claims = new List<Claim>
        {
            new Claim("name", "TestUser"),
            new Claim(ClaimTypes.Name, "TestUser"),
            new Claim(ClaimTypes.Role, "Admin"),
        };
        var identity = new ClaimsIdentity(claims, "Test");
        context.User = new ClaimsPrincipal(identity);
        await next();
    });
});
