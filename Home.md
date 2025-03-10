He modificado mi BGG y ahora ya hace Login y devuelve los claims cuando llamo a getClaims:

using BffProject.Api;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.OpenIdConnect;
using Microsoft.AspNetCore.Authorization;
using Microsoft.Identity.Web;

var builder = WebApplication.CreateBuilder(args);


builder.Services.AddAuthentication(OpenIdConnectDefaults.AuthenticationScheme)
  .AddMicrosoftIdentityWebApp(builder.Configuration.GetSection("AzureAd"))
  .EnableTokenAcquisitionToCallDownstreamApi(["openid", "profile", "email", "api://3c9f8958-eb63-43ed-a4eb-a22476ac74b0/omega_console_api"])
  .AddInMemoryTokenCaches();

builder.Services.Configure<CookieAuthenticationOptions>(CookieAuthenticationDefaults.AuthenticationScheme, o =>
{
  o.Cookie.Name = "__Host-spa";
  o.Cookie.SameSite = SameSiteMode.None;
  o.Cookie.SecurePolicy = CookieSecurePolicy.Always;
  o.SlidingExpiration = true;
  o.Events.OnRedirectToLogin = (context) =>
  {
    context.Response.StatusCode = StatusCodes.Status401Unauthorized;
    return Task.CompletedTask;
  };
});


builder.Services.AddAuthorization();

builder.Services.AddDistributedMemoryCache();

builder.Services.AddCors(options =>
{
  options.AddDefaultPolicy(b =>
  {
    b.WithOrigins("http://localhost:4200").AllowAnyHeader().AllowAnyMethod().AllowCredentials();
  });
});

builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"))
    .AddTransforms<CustomTransformProvider>();


var app = builder.Build();

app.UseCors();
app.UseAuthentication();
app.UseAuthorization();

//Endpoints de logado
app.MapGet("bff/login", async (HttpContext context) =>
{
  if (!context.User.Identity?.IsAuthenticated ?? false)
  {
    await context.ChallengeAsync(OpenIdConnectDefaults.AuthenticationScheme);
  }
  else
  {
    context.Response.Redirect("http://localhost:4200/");
  }
});

app.MapPost("bff/logout", [Authorize] async (HttpContext context) =>
{
  await context.SignOutAsync();
  context.Response.Redirect("http://localhost:4200/");
});

app.MapGet("/bff/getClaims", [Authorize] async (HttpContext context) =>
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

app.MapReverseProxy();
app.UseSpaYarp();
app.Run();


using Microsoft.Identity.Web;
using Yarp.ReverseProxy.Transforms.Builder;
using Yarp.ReverseProxy.Transforms;

namespace BffProject.Api;

internal class CustomTransformProvider : ITransformProvider
{
  public void Apply(TransformBuilderContext c)
  {
    c.RequestTransforms.Add(new CustomRequestTransform());
  }

  public void ValidateCluster(TransformClusterValidationContext context)
  {

  }

  public void ValidateRoute(TransformRouteValidationContext context)
  {
  }
}
public class CustomRequestTransform : RequestTransform
{
  public override async ValueTask ApplyAsync(RequestTransformContext context)
  {
    var tokenAcq = context.HttpContext.RequestServices.GetRequiredService<ITokenAcquisition>();
    try
    {
      var accessToken = await tokenAcq.GetAccessTokenForUserAsync(new[] { "openId", "profile", "email", "api://3c9f8958-eb63-43ed-a4eb-a22476ac74b0/omega_console_api" });
      context.ProxyRequest.Headers.Authorization = new System.Net.Http.Headers.AuthenticationHeaderValue("Bearer", accessToken);
    }
    catch (MicrosoftIdentityWebChallengeUserException)
    {
      context.HttpContext.Response.Redirect("http://localhost:5200/login");
    }
  }
}



Pero cuando llamo al método Logout me devuelve este error:

<html>
<body>
<!--StartFragment--><div tabindex="-1" class="console-message-wrapper console-error-level" jslog="Item; context: console-message; track: click, keydown: ArrowUp|ArrowDown|ArrowLeft|ArrowRight|Enter|Space|Home|End" role="log" aria-label="Access to XMLHttpRequest at 'http://localhost:4200/' (redirected from 'https://localhost:7234/bff/logout') from origin 'http://localhost:4200' has been blocked by CORS policy: The value of the 'Access-Control-Allow-Credentials' header in the response is '' which must be 'true' when the request's credentials mode is 'include'. The credentials mode of requests initiated by the XMLHttpRequest is controlled by the withCredentials attribute." style="box-sizing: border-box; min-width: 0px; min-height: 0px; display: flex; flex-direction: column; margin: 4px; border-radius: 5px; --console-color-black: #000; --console-color-red: #a00; --console-color-green: #0a0; --console-color-yellow: #a50; --console-color-blue: #00a; --console-color-magenta: #a0a; --console-color-cyan: #0aa; --console-color-gray: #aaa; --console-color-darkgray: #555; --console-color-lightred: #f55; --console-color-lightgreen: #5f5; --console-color-lightyellow: #ff5; --console-color-lightblue: #55f; --console-color-ightmagenta: #f5f; --console-color-lightcyan: #5ff; --console-color-white: #fff; background-color: var(--sys-color-surface-error); --message-corner-rounder-background: var(--sys-color-surface-error); color: rgb(31, 31, 31); font-family: consolas, &quot;lucida console&quot;, &quot;courier new&quot;, monospace; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="console-row-wrapper" style="box-sizing: border-box; min-width: 0px; min-height: 0px; display: flex; flex-direction: row;"><div class="console-message" style="box-sizing: border-box; min-width: 0px; min-height: 17px; clear: right; position: relative; padding: 3px 22px 1px 0px; margin-left: 24px; flex: 1 1 auto; display: flex;"><div class="console-message-stack-trace-toggle" style="box-sizing: border-box; min-width: 0px; min-height: 0px; flex: 1 1 auto; display: flex; flex-direction: row; align-items: flex-start; margin-top: -1px;"><div class="console-message-stack-trace-wrapper" aria-label="localhost/:1  Access to XMLHttpRequest at 'http://localhost:4200/' (redirected from 'https://localhost:7234/bff/logout') from origin 'http://localhost:4200' has been blocked by CORS policy: The value of the 'Access-Control-Allow-Credentials' header in the response is '' which must be 'true' when the request's credentials mode is 'include'. The credentials mode of requests initiated by the XMLHttpRequest is controlled by the withCredentials attribute. Tabla de pila contraída" style="box-sizing: border-box; min-width: 0px; min-height: 0px; --override-display-stack-preview-toggle-link: none; flex: 1 1 auto; display: flex; flex-direction: column; align-items: stretch;"><div aria-expanded="false" tabindex="-1" style="box-sizing: border-box; min-width: 0px; min-height: 0px; flex: 0 0 auto;"><span class="source-code" style="box-sizing: border-box; min-width: 0px; min-height: 0px; font-family: var(--source-code-font-family); white-space: pre-wrap; font-size: var(--source-code-font-size) !important; line-height: 1.2;"><span class="console-message-text" style="box-sizing: border-box; min-width: 0px; min-height: 0px; color: rgb(225, 0, 0);">Access to XMLHttpRequest at '<button class="devtools-link text-button link-style" jslog="Link; context: url; track: click" role="link" tabindex="-1" style="box-sizing: border-box; min-width: 0px; min-height: 0px; font: inherit; color: var(--sys-color-primary); text-decoration: underline; outline-offset: 2px; margin: 0px; height: unset; border: none; border-radius: 2px; padding: 0px !important; background: none !important; flex: 0 0 auto; white-space: nowrap; cursor: pointer; outline: none; max-width: 100%; overflow: hidden; text-overflow: ellipsis; word-break: break-all;">http://localhost:4200/</button>' (redirected from '<button class="devtools-link text-button link-style" jslog="Link; context: url; track: click" role="link" tabindex="-1" style="box-sizing: border-box; min-width: 0px; min-height: 0px; font: inherit; color: var(--sys-color-primary); text-decoration: underline; outline-offset: 2px; margin: 0px; height: unset; border: none; border-radius: 2px; padding: 0px !important; background: none !important; flex: 0 0 auto; white-space: nowrap; cursor: pointer; outline: none; max-width: 100%; overflow: hidden; text-overflow: ellipsis; word-break: break-all;">https://localhost:7234/bff/logout</button>') from origin '<button class="devtools-link text-button link-style" jslog="Link; context: url; track: click" role="link" tabindex="-1" style="box-sizing: border-box; min-width: 0px; min-height: 0px; font: inherit; color: var(--sys-color-primary); text-decoration: underline; outline-offset: 2px; margin: 0px; height: unset; border: none; border-radius: 2px; padding: 0px !important; background: none !important; flex: 0 0 auto; white-space: nowrap; cursor: pointer; outline: none; max-width: 100%; overflow: hidden; text-overflow: ellipsis; word-break: break-all;">http://localhost:4200</button>' has been blocked by CORS policy: The value of the 'Access-Control-Allow-Credentials' header in the response is '' which must be 'true' when the request's credentials mode is 'include'. The credentials mode of requests initiated by the XMLHttpRequest is controlled by the withCredentials attribute.</span></span></div></div></div></div></div></div><div tabindex="-1" class="console-message-wrapper console-error-level" jslog="Item; context: console-message; track: click, keydown: ArrowUp|ArrowDown|ArrowLeft|ArrowRight|Enter|Space|Home|End" role="log" aria-label="Failed to load resource: net::ERR_FAILED" style="box-sizing: border-box; min-width: 0px; min-height: 0px; display: flex; flex-direction: column; margin: 4px; border-radius: 5px; --console-color-black: #000; --console-color-red: #a00; --console-color-green: #0a0; --console-color-yellow: #a50; --console-color-blue: #00a; --console-color-magenta: #a0a; --console-color-cyan: #0aa; --console-color-gray: #aaa; --console-color-darkgray: #555; --console-color-lightred: #f55; --console-color-lightgreen: #5f5; --console-color-lightyellow: #ff5; --console-color-lightblue: #55f; --console-color-ightmagenta: #f5f; --console-color-lightcyan: #5ff; --console-color-white: #fff; background-color: var(--sys-color-surface-error); --message-corner-rounder-background: var(--sys-color-surface-error); color: rgb(31, 31, 31); font-family: consolas, &quot;lucida console&quot;, &quot;courier new&quot;, monospace; font-size: 12px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="console-row-wrapper" style="box-sizing: border-box; min-width: 0px; min-height: 0px; display: flex; flex-direction: row;"><div class="console-message" style="box-sizing: border-box; min-width: 0px; min-height: 17px; clear: right; position: relative; padding: 3px 22px 1px 0px; margin-left: 24px; flex: 1 1 auto; display: flex;"><devtools-icon role="presentation" name="cross-circle-filled" class="message-level-icon" aria-label="Error" style="flex: 1 1 auto; display: inline-block; width: 14px; height: 14px; color: var(--icon-error); vertical-align: sub; position: absolute; box-sizing: border-box; min-width: 0px; min-height: 0px; left: -17px; top: 3px; user-select: none;"><span style="display: block; width: 14px; height: 14px; background-color: currentcolor; mask: var(--icon-url) center / contain no-repeat; --icon-url: var(--image-file-cross-circle-filled);"></span></devtools-icon><div class="console-message-stack-trace-toggle" style="box-sizing: border-box; min-width: 0px; min-height: 0px; flex: 1 1 auto; display: flex; flex-direction: row; align-items: flex-start; margin-top: -1px;"><div class="console-message-stack-trace-wrapper" aria-label="app.component.ts:27   GET http://localhost:4200/ net::ERR_FAILED 200 (OK) Tabla de pila expandida" style="box-sizing: border-box; min-width: 0px; min-height: 0px; --override-display-stack-preview-toggle-link: none; flex: 1 1 auto; display: flex; flex-direction: column; align-items: stretch;"><div aria-expanded="true" tabindex="-1" style="box-sizing: border-box; min-width: 0px; min-height: 0px; flex: 0 0 auto;"><devtools-icon role="presentation" name="triangle-down" class="console-message-expand-icon" style="flex-grow: 0; flex-shrink: 0; display: inline-block; width: 20px; height: 20px; color: var(--preset-icon-color); vertical-align: baseline; position: relative; box-sizing: border-box; min-width: 0px; min-height: 0px; margin-bottom: -4px;"><span style="display: block; width: 20px; height: 20px; background-color: currentcolor; mask: var(--icon-url) center / contain no-repeat; --icon-url: var(--image-file-triangle-down);"></span></devtools-icon><span class="source-code" style="box-sizing: border-box; min-width: 0px; min-height: 0px; font-family: var(--source-code-font-family); white-space: pre-wrap; font-size: var(--source-code-font-size) !important; line-height: 1.2;"><span class="console-message-anchor" style="box-sizing: border-box; min-width: 0px; min-height: 0px; float: right; text-align: right; max-width: 100%; margin-left: 4px;"><button class="devtools-link text-button link-style" jslog="Link; context: script-location; track: click" role="link" tabindex="-1" title="http://localhost:4200/src/app/app.component.ts:27" style="box-sizing: border-box; min-width: 0px; min-height: 0px; font: inherit; color: var(--sys-color-primary); text-decoration: underline; outline-offset: 2px; margin: 0px; height: unset; border: none; border-radius: 2px; padding: 0px !important; background: none !important; flex: 0 0 auto; white-space: nowrap; cursor: pointer; outline: none; max-width: 100%; overflow: hidden; text-overflow: ellipsis; word-break: break-all;">app.component.ts:27</button> <devtools-request-link-icon class="resource-links" style="display: inline-block; white-space: nowrap; color: inherit; font-size: inherit; font-family: inherit; box-sizing: border-box; min-width: 0px; min-height: 0px; margin-top: -1px; margin-bottom: -2px;"><button class=" link " title="Haga clic para abrir el panel de red y mostrar la solicitud de la dirección URL: https://localhost:7234/bff/logout" jslog="Link; context: request; track: click" style="border: none; background: transparent; margin: 0px; padding: 0px; font-family: inherit; font-size: inherit; color: inherit; cursor: pointer;"><devtools-icon name="arrow-up-down-circle" role="presentation" style="flex-grow: 0; flex-shrink: 0; display: inline-block; width: 16px; height: 16px; color: var(--icon-link); vertical-align: middle; position: relative;"><span style="display: block; width: 16px; height: 16px; background-color: currentcolor; mask: var(--icon-url) center / contain no-repeat; --icon-url: var(--image-file-arrow-up-down-circle);"></span></devtools-icon></button></devtools-request-link-icon> <devtools-icon role="button" class="resource-links console-search-icon console-ask-copilot-icon" name="edge-copilot" title="Pregunta a Copilot: Explica este error" aria-label="Failed to load resource: net::ERR_FAILED" tabindex="0" style="flex-grow: 0; flex-shrink: 0; display: inline-block; width: 14px; height: 14px; color: var(--accent-foreground-rest); vertical-align: sub; position: relative; box-sizing: border-box; min-width: 0px; min-height: 0px; mask: var(--image-file-edge-copilot) center / 14px no-repeat; background-color: var(--accent-foreground-rest); margin-bottom: -2px; margin-top: -1px;"><span style="display: block; width: 14px; height: 14px; background-color: currentcolor; mask: var(--icon-url) center / contain no-repeat; --icon-url: var(--image-file-edge-copilot);"></span></devtools-icon> </span><span class="console-message-text" style="box-sizing: border-box; min-width: 0px; min-height: 0px; color: rgb(225, 0, 0);">GET <button class="devtools-link text-button link-style" jslog="Link; context: network-request; track: click" role="link" tabindex="-1" style="box-sizing: border-box; min-width: 0px; min-height: 0px; font: inherit; color: var(--sys-color-primary); text-decoration: underline; outline-offset: 2px; margin: 0px; height: unset; border: none; border-radius: 2px; padding: 0px !important; background: none !important; flex: 0 0 auto; white-space: nowrap; cursor: pointer; outline: none; max-width: 100%; overflow: hidden; text-overflow: ellipsis; word-break: break-all;">http://localhost:4200/</button> net::ERR_FAILED 200 (OK)</span></span></div><div class="" role="group" style="box-sizing: border-box; min-width: 0px; min-height: 0px; flex: 0 0 auto;"><span class="monospace stack-preview-container width-constrained" style="display: inline-block; --monospace-font-size: 12px; --monospace-font-family: consolas, lucida console, courier new, monospace; --source-code-font-size: 12px; --source-code-font-family: consolas, lucida console, courier new, monospace; width: 818px; box-sizing: border-box; min-width: 0px; min-height: 0px; font-family: var(--monospace-font-family); font-size: var(--monospace-font-size) !important;">
  | logout | @ | app.component.ts:27
-- | -- | -- | --
  | AppComponent_Template_button_click_7_listener | @ | app.component.html:189
  | Zone - HTMLButtonElement.addEventListener:click |   |  
  | AppComponent_Template | @ | app.component.html:189
  | Zone - Promise.then |   |  
  | (anónimo) | @ | main.ts:5
  |  

</span></div></div></div></div></div></div><!--EndFragment-->
</body>
</html>