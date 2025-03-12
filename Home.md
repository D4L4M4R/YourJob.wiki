var reverseProxyConfig = builder.Configuration.GetSection("ReverseProxy").GetChildren();
foreach (var item in reverseProxyConfig)
{
    Console.WriteLine($"🔍 Configuración de YARP: {item.Key} => {item.Value}");
}
