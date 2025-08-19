using System;
using System.Collections.Generic;
using System.Net;
using System.Net.Http;
using System.Text;
using System.Text.Json;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.TestHost;
using Xunit;

public class ImagesService_SendImages_Tests
{
    [Fact]
    public async Task SendImages_ok_devuelve_id_por_fichero()
    {
        // Server de prueba muy simple
        var builder = new WebHostBuilder().Configure(app =>
        {
            // GET de la imagen que pedirá ImagesProvider
            app.MapGet("/front.jpg", async ctx =>
            {
                ctx.Response.ContentType = "image/jpeg";
                await ctx.Response.Body.WriteAsync(Encoding.UTF8.GetBytes("fake-image"));
            });
            // POST de subida (devuelve { id })
            app.MapPost("/sellers/{sellerId}/ads/{adId}/images", async ctx =>
            {
                ctx.Response.StatusCode = 200;
                ctx.Response.ContentType = "application/json";
                var id = Guid.Parse("aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa");
                await ctx.Response.WriteAsync(JsonSerializer.Serialize(new { id }));
            });
        });

        using var server = new TestServer(builder);
        using var client = server.CreateClient();
        var baseUrl = server.BaseAddress.ToString().TrimEnd('/');

        var service = new ImagesService(); // tu clase con el método
        var result = await service.SendImages(
            client,
            campaignId: "cmp-1",
            sellerId: "SELLER1",
            adId: "AD9",
            baseUrl: $"{baseUrl}/sellers/{{0}}/ads/{{1}}/images",
            imageUris: new[] { new Uri($"{baseUrl}/front.jpg") });

        Assert.NotNull(result);
        Assert.Single(result);
        Assert.Equal(Guid.Parse("aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa"), result["front.jpg"]);
    }

    [Fact]
    public async Task SendImages_error_http_pone_GuidEmpty()
    {
        var builder = new WebHostBuilder().Configure(app =>
        {
            app.MapGet("/front.jpg", async ctx =>
            {
                ctx.Response.ContentType = "image/jpeg";
                await ctx.Response.Body.WriteAsync(Encoding.UTF8.GetBytes("fake-image"));
            });
            app.MapPost("/sellers/{sellerId}/ads/{adId}/images", async ctx =>
            {
                ctx.Response.StatusCode = 400;
                ctx.Response.ContentType = "application/json";
                await ctx.Response.WriteAsync("{\"error\":\"bad\"}");
            });
        });

        using var server = new TestServer(builder);
        using var client = server.CreateClient();
        var baseUrl = server.BaseAddress.ToString().TrimEnd('/');

        var service = new ImagesService();
        var result = await service.SendImages(
            client,
            campaignId: "cmp-1",
            sellerId: "SELLER1",
            adId: "AD9",
            baseUrl: $"{baseUrl}/sellers/{{0}}/ads/{{1}}/images",
            imageUris: new[] { new Uri($"{baseUrl}/front.jpg") });

        Assert.NotNull(result);
        Assert.Single(result);
        Assert.Equal(Guid.Empty, result["front.jpg"]);
    }
}
