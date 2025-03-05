var builder = WebApplication.CreateBuilder(args);

// Configurar HttpClientFactory para la API de Owners
builder.Services.AddHttpClient("ownersApi", client =>
{
    client.BaseAddress = new Uri("https://api.tuempresa.com/");
    client.DefaultRequestHeaders.Add("Accept", "application/json");
});

// Si necesitas autenticación en las llamadas a la API de Owners, usa un DelegatingHandler
builder.Services.AddHttpClient("ownersApiSecure", client =>
{
    client.BaseAddress = new Uri("https://api.tuempresa.com/");
    client.DefaultRequestHeaders.Add("Accept", "application/json");
}).AddHttpMessageHandler<AuthenticationDelegatingHandler>();

// Agregar el DelegatingHandler como servicio
builder.Services.AddTransient<AuthenticationDelegatingHandler>();

var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
app.MapReverseProxy();
app.Run();
