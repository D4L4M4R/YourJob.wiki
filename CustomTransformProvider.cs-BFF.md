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
