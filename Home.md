var reverseProxyChildrenConfig = builder.Configuration.GetSection("ReverseProxy:Routes").GetChildren();
foreach (var item in reverseProxyChildrenConfig)
{
  Debug.WriteLine($"🔍 Configuración de YARP: {item.Key} => {item.Value}");
}