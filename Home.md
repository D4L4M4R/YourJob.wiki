Compilando la solución me da este error:

Severity	Code	Description	Project	File	Line	Suppression State
Error (active)	NU1605	Warning As Error: Detected package downgrade: Azure.Identity from 1.13.2 to 1.13.1. Reference the package directly from the project to select a different version. 
 Plasma2API_Order_Controllers.Test -> OmegaAPI -> MarketplaceCommunicator -> Azure.Identity (>= 1.13.2) 
 Plasma2API_Order_Controllers.Test -> OmegaAPI -> Azure.Identity (>= 1.13.1)	Plasma2API_Order_Controllers.Test	C:\Projects\Omega-API\Plasma2API\Plasma2API_Order_Controllers.Test\Plasma2API_Order_Controllers.Test.csproj	1	


Mi jefe me ha dicho esto:
"
Mira en consolida "packages en la solución"
 
Que ese paquete esté la misma versión en todos los sitios...
 
Azure.Identity
"

Yo he hecho un RestorNugetPackages pero me sigue saliendo el error. He buscado "1.13.1" en toda la solución pero no aparecen resultados.