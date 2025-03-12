var reverseProxyChildrenConfig = builder.Configuration.GetSection("ReverseProxy:Routes").GetChildren();
foreach (var item in reverseProxyChildrenConfig)
{
  Debug.WriteLine($"🔍 Configuración de YARP: {item.Key} => {item.Value}");
}



<HTML>
<head>
<title>Document</title></head>
<body>
<!--StartFragment-->

  | Name | Value | Type
-- | -- | -- | --
◢ | reverseProxyChildrenConfig | Count = 4 | System.Collections.Generic.IEnumerable<Microsoft.Extensions.Configuration.IConfigurationSection> {System.Collections.Generic.List<Microsoft.Extensions.Configuration.IConfigurationSection>}
  | ◢ [0] | Path = ReverseProxy:Routes:consoleAPI, Sections = 6 | Microsoft.Extensions.Configuration.IConfigurationSection {Microsoft.Extensions.Configuration.ConfigurationSection}
  | Key | "consoleAPI" | string
  | Path | "ReverseProxy:Routes:consoleAPI" | string
  | Provider | null | Microsoft.Extensions.Configuration.IConfigurationProvider
  | ▶ Sections | Count = 6 | System.Collections.Generic.List<Microsoft.Extensions.Configuration.ConfigurationSectionDebugView>
  | Value | null | string
  | ▶ Raw View |   |  
  | ◢ [1] | Path = ReverseProxy:Routes:omega, Sections = 6 | Microsoft.Extensions.Configuration.IConfigurationSection {Microsoft.Extensions.Configuration.ConfigurationSection}
  | Key | "omega" | string
  | Path | "ReverseProxy:Routes:omega" | string
  | Provider | null | Microsoft.Extensions.Configuration.IConfigurationProvider
  | ▶ Sections | Count = 6 | System.Collections.Generic.List<Microsoft.Extensions.Configuration.ConfigurationSectionDebugView>
  | Value | null | string
  | ▶ Raw View |   |  
  | ◢ [2] | Path = ReverseProxy:Routes:partners, Sections = 6 | Microsoft.Extensions.Configuration.IConfigurationSection {Microsoft.Extensions.Configuration.ConfigurationSection}
  | Key | "partners" | string
  | Path | "ReverseProxy:Routes:partners" | string
  | Provider | null | Microsoft.Extensions.Configuration.IConfigurationProvider
  | ▶ Sections | Count = 6 | System.Collections.Generic.List<Microsoft.Extensions.Configuration.ConfigurationSectionDebugView>
  | Value | null | string
  | ▶ Raw View |   |  
  | ◢ [3] | Path = ReverseProxy:Routes:specialOffers, Sections = 6 | Microsoft.Extensions.Configuration.IConfigurationSection {Microsoft.Extensions.Configuration.ConfigurationSection}
  | Key | "specialOffers" | string
  | Path | "ReverseProxy:Routes:specialOffers" | string
  | Provider | null | Microsoft.Extensions.Configuration.IConfigurationProvider
  | ▶ Sections | Count = 6 | System.Collections.Generic.List<Microsoft.Extensions.Configuration.ConfigurationSectionDebugView>
  | Value | null | string
  | ▶ Raw View |   |  


<!--EndFragment-->
</body>
</HTML>
