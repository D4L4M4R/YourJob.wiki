app.MapPost("bff/logout", [Authorize] async (HttpContext context) =>
{
    // 🔥 1️⃣ Cerrar sesión localmente en el BFF (eliminar cookies)
    await context.SignOutAsync();

    // 🔥 2️⃣ Cerrar sesión en Azure AD
    var logoutUri = $"{context.Request.Scheme}://{context.Request.Host}/signout-oidc";
    var properties = new AuthenticationProperties { RedirectUri = logoutUri };

    await context.SignOutAsync(OpenIdConnectDefaults.AuthenticationScheme, properties);
    
    // 🔥 3️⃣ Responder con JSON para que Angular pueda redirigir correctamente
    context.Response.ContentType = "application/json";
    await context.Response.WriteAsync("{\"message\": \"Logout successful\"}");
});




logout(): void {
  this.http.post('https://localhost:7234/bff/logout', {}, { withCredentials: true })
    .subscribe(() => {
      window.location.href = "https://localhost:7234/signout-oidc";
    }, error => {
      console.error("Error en logout:", error);
    });
}
