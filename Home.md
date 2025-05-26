public ClaimsPrincipal User => HttpContext?.User!;

User?.Identity?.Name

var userName = User?.Claims.Where(x => x.Type == "name").SingleOrDefault()?.Value ?? "";