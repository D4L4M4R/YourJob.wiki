builder.Services.Configure<CookieAuthenticationOptions>(CookieAuthenticationDefaults.AuthenticationScheme, options =>
{
    options.Cookie.Name = "__Host-spa"; // 🔥 Nombre de la cookie de sesión
    options.Cookie.SameSite = SameSiteMode.Lax; // 🔥 Permite compartir cookies entre Angular y BFF
    options.Cookie.SecurePolicy = CookieSecurePolicy.Always; // 🔥 Requiere HTTPS
    options.Cookie.HttpOnly = true; // 🔥 Protege contra acceso de JavaScript
    options.ExpireTimeSpan = TimeSpan.FromMinutes(60); // 🔥 Duración de la sesión
    options.SlidingExpiration = true; // 🔥 Renueva la cookie en cada petición
});
