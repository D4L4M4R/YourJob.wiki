por qué, pese a mockear httpClientFactory, en el método DoAccess obtengo este error:

System.NullReferenceException: 'Object reference not set to an instance of an object.'
client was null.

En esta línea:

var client = httpClientFactory.CreateClient(InfrastructureConstants.OmegaSimplyClientGetToken);

El problema es que cuando intenta hacer esto:

var response = await client.SendAsync(request);

client es null