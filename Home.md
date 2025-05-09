En la línea:

await act.Should().ThrowAsync(expectedExceptionType);

me da este error en el ThrowAsync:

Severity	Code	Description	Project	File	Line	Suppression State
Error (active)	CS0411	The type arguments for method 'AsyncFunctionAssertions<Task, NonGenericAsyncFunctionAssertions>.ThrowAsync<TException>(string, params object[])' cannot be inferred from the usage. Try specifying the type arguments explicitly.	OmegaPartnerAPI.IntegrationsTests	C:\Projects\Omega-Partner-API\OmegaPartnerAPI\OmegaPartnerAPI.IntegrationsTests\Services\OrderServiceBaseTests_L0.cs	353	


Si lo pongo así:

await act.Should().ThrowAsync<expectedExceptionType>();

Me da este error:

Severity	Code	Description	Project	File	Line	Suppression State
Error (active)	CS0118	'expectedExceptionType' is a variable but is used like a type	OmegaPartnerAPI.IntegrationsTests	C:\Projects\Omega-Partner-API\OmegaPartnerAPI\OmegaPartnerAPI.IntegrationsTests\Services\OrderServiceBaseTests_L0.cs	353	


