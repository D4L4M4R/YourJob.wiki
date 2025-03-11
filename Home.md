app.MapGet("bff/logout", async (HttpContext context) =>
{
    // 🔥 1️⃣ Cerrar sesión en el BFF (eliminar cookies)
    await context.SignOutAsync(CookieAuthenticationDefaults.AuthenticationScheme);

    // 🔥 2️⃣ Redirigir a la página de logout de Azure AD
    var logoutUrl = "https://login.microsoftonline.com/common/oauth2/logout?post_logout_redirect_uri=http://localhost:4200/";
    
    context.Response.Redirect(logoutUrl);
});
