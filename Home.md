Tengo en una api en .Net Core 8 esto:

public ClaimsPrincipal User => HttpContext?.User!;

En un endpoint tenía esto:

User?.Identity?.Name

pero me he dado cuenta de que llega a null.

Y he tenido que hacer esto para recuperar el nombre del usuario:

var userName = User?.Claims.Where(x => x.Type == "name").SingleOrDefault()?.Value ?? "";

por qué User?.Identity llega a null?