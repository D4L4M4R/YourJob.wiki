using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Authorization;

[Route("auth")]
[ApiController]
public class AuthController : ControllerBase
{
    [HttpGet("check")]
    [Authorize]
    public IActionResult CheckAuthentication()
    {
        return Ok(new { Message = "Authenticated", User = User.Identity.Name });
    }
}
