app.MapGet("/bff/getClaims", async (HttpContext context) =>
{
    if (!context.User.Identity?.IsAuthenticated ?? false)
    {
        context.Response.StatusCode = StatusCodes.Status401Unauthorized;
        await context.Response.WriteAsync("Usuario no autenticado");
        return;
    }

    var claims = context.User.Claims.Select(c => new { c.Type, c.Value }).ToList();
    await context.Response.WriteAsJsonAsync(claims);
});
