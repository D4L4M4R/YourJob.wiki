using Microsoft.AspNetCore.Mvc;
using System.Net.Http;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Authorization;

[Route("owners")]
[ApiController]
public class OwnersController : ControllerBase
{
    private readonly HttpClient _httpClient;

    public OwnersController(IHttpClientFactory httpClientFactory)
    {
        _httpClient = httpClientFactory.CreateClient("ownersApi");
    }

    // Endpoint SIN seguridad
    [HttpGet("public")]
    public async Task<IActionResult> GetOwnersPublic()
    {
        var response = await _httpClient.GetAsync("owners");
        if (!response.IsSuccessStatusCode) return StatusCode((int)response.StatusCode);
        
        var content = await response.Content.ReadAsStringAsync();
        return Content(content, "application/json");
    }

    // Endpoint CON seguridad
    [HttpGet("secure")]
    [Authorize]
    public async Task<IActionResult> GetOwnersSecure()
    {
        var response = await _httpClient.GetAsync("owners");
        if (!response.IsSuccessStatusCode) return StatusCode((int)response.StatusCode);
        
        var content = await response.Content.ReadAsStringAsync();
        return Content(content, "application/json");
    }
}
