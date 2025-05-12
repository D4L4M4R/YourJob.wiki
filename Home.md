using Microsoft.AspNetCore.Http;
using System.IO;
using System.Text;

private HttpContext CreateHttpContext()
{
    var context = new DefaultHttpContext();
    context.Response.Body = new MemoryStream();
    return context;
}

private async Task<string> ReadResponseBody(HttpContext context)
{
    context.Response.Body.Seek(0, SeekOrigin.Begin);
    using var reader = new StreamReader(context.Response.Body, Encoding.UTF8);
    return await reader.ReadToEndAsync();
}
