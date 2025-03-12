Tengo este método en el BFF que me devuelve bien los claims:

app.MapGet("auth/claims", [Authorize] async (HttpContext context) =>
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

El formato en el que los recibo es algo así:

0: {type: 'aio', value: }
1: {type: 'ctry', value: }
2: {type: 'http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress', value: }
3: {type: 'name', value: }
4: {type: 'http://schemas.microsoft.com/identity/claims/objectidentifier', value: }
5: {type: 'preferred_username', value: }
6: {type: 'rh', value: }
7: {type: 'http://schemas.microsoft.com/ws/2008/06/identity/claims/role', value: }
8: {type: 'sid', value: }
9: {type: 'http://schemas.xmlsoap.org/ws/2005/05/identity/claims/nameidentifier', value: }
10: {type: 'http://schemas.microsoft.com/identity/claims/tenantid', value: }
11: {type: 'uti', value: }
12: {type: 'utid', value: }
13: {type: 'uid', value: }


Cuando llamaba a la librería de Msal desde Angular obtenía los claims y los roles con este formato:

authorityType = 'MSSTS'
environment = 'login.windows.net'
homeAccountId = 
idToken = 
idTokenClaims = {
	aio = 
	aud = 
	ctry = 'ES'
	email = 
	exp = 
	iat = 
	iss = 
	name = 
	nbf = 
	nonce = 
	oid = 
	preferred_username = 
	rh = 
	roles = {
		0 = 'GlobalAdmin'
	}
}
localAccountId = 
name = 
nativeAccountId = 
tenantId = 
tenantProfiles = {
	size: 1, 757bdf2a-9…554650622 => {tenantId: '…', …}}
username = 


Cómo puedo mapear del BFF los datos para mapearlos como lo hacía antes desde Angular llamando a Msal? Necesitaré los roles también
