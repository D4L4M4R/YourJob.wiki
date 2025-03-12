app.MapGet("auth/claims", [Authorize] async (HttpContext context) =>
{
    if (!context.User.Identity?.IsAuthenticated ?? false)
    {
        context.Response.StatusCode = StatusCodes.Status401Unauthorized;
        await context.Response.WriteAsync("Usuario no autenticado");
        return;
    }

    // Extraer claims
    var claimsDictionary = context.User.Claims.ToDictionary(c => c.Type, c => c.Value);

    // Extraer roles (los roles pueden venir en múltiples claims con el mismo type)
    var roles = context.User.Claims
        .Where(c => c.Type == "http://schemas.microsoft.com/ws/2008/06/identity/claims/role")
        .Select(c => c.Value)
        .ToList();

    // Construir la estructura de respuesta similar a MSAL
    var response = new
    {
        authorityType = "MSSTS",
        environment = "login.windows.net",
        homeAccountId = claimsDictionary.GetValueOrDefault("http://schemas.microsoft.com/identity/claims/objectidentifier"),
        idToken = "", // Puedes agregarlo si lo tienes disponible
        idTokenClaims = new
        {
            aio = claimsDictionary.GetValueOrDefault("aio"),
            aud = claimsDictionary.GetValueOrDefault("aud"),
            ctry = claimsDictionary.GetValueOrDefault("ctry"),
            email = claimsDictionary.GetValueOrDefault("http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress"),
            exp = claimsDictionary.GetValueOrDefault("exp"),
            iat = claimsDictionary.GetValueOrDefault("iat"),
            iss = claimsDictionary.GetValueOrDefault("iss"),
            name = claimsDictionary.GetValueOrDefault("name"),
            nbf = claimsDictionary.GetValueOrDefault("nbf"),
            nonce = claimsDictionary.GetValueOrDefault("nonce"),
            oid = claimsDictionary.GetValueOrDefault("http://schemas.microsoft.com/identity/claims/objectidentifier"),
            preferred_username = claimsDictionary.GetValueOrDefault("preferred_username"),
            rh = claimsDictionary.GetValueOrDefault("rh"),
            roles = roles, // Array de roles
            sid = claimsDictionary.GetValueOrDefault("sid"),
            sub = claimsDictionary.GetValueOrDefault("http://schemas.xmlsoap.org/ws/2005/05/identity/claims/nameidentifier"),
            tenantId = claimsDictionary.GetValueOrDefault("http://schemas.microsoft.com/identity/claims/tenantid"),
            uti = claimsDictionary.GetValueOrDefault("uti"),
            utid = claimsDictionary.GetValueOrDefault("utid"),
            uid = claimsDictionary.GetValueOrDefault("uid"),
        },
        localAccountId = claimsDictionary.GetValueOrDefault("uid"),
        name = claimsDictionary.GetValueOrDefault("name"),
        nativeAccountId = claimsDictionary.GetValueOrDefault("nativeAccountId"),
        tenantId = claimsDictionary.GetValueOrDefault("http://schemas.microsoft.com/identity/claims/tenantid"),
        tenantProfiles = new Dictionary<string, object>
        {
            { claimsDictionary.GetValueOrDefault("http://schemas.microsoft.com/identity/claims/tenantid"), new { tenantId = claimsDictionary.GetValueOrDefault("http://schemas.microsoft.com/identity/claims/tenantid") } }
        },
        username = claimsDictionary.GetValueOrDefault("preferred_username")
    };

    await context.Response.WriteAsJsonAsync(response);
});
