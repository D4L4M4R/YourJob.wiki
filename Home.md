var builder = WebApplication.CreateBuilder(args);

// Configurar autenticación
builder.Services.AddAuthentication("Bearer")
    .AddJwtBearer("Bearer", options =>
    {
        options.Authority = builder.Configuration["ISSettings:uri"];
        options.Audience = "api";
    });

builder.Services.AddAuthorization();

// Configurar YARP
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));

builder.Services.AddHttpClient();

// Configurar Middleware de Autenticación
builder.Services.AddTransient<AuthenticationDelegatingHandler>();

var app = builder.Build();

// Middleware
app.UseAuthentication();
app.UseAuthorization();
app.MapReverseProxy();
app.Run();
