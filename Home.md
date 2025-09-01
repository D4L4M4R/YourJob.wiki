En este test:

[Theory]
[InlineData(0, false)]
[InlineData(2, false)]
[InlineData(0, true)]
public async Task ProcessResult_ShouldReturnFalse_WhenThereAreErrors(int errorCount, bool warningsOnly)
{
    var client = new HttpClient();
    var sut = new AutoscoutSubmitPrices("-", client, new AutoscoutSettings(), TestHelper.GetMappingDictionary());
    // simulamos errores
    for (int i = 0; i < errorCount; i++)
    {
        sut.Errors.Add(new Error { Description = "e", ErrorType = warningsOnly ? Error.Type.Warning : Error.Type.Error });
    }

    var ok = await sut.ProcessResult();

    // En esta clase ProcessResult devuelve false si hay cualquier error/warning registrado.
    (errorCount > 0 ? ok.Should().BeFalse() : ok.Should().BeTrue());
}

Me da error en la línea
(errorCount > 0 ? ok.Should().BeFalse() : ok.Should().BeTrue());

y me dice esto:

Severity	Code	Description	Project	File	Line	Suppression State
Error (active)	CS0201	Only assignment, call, increment, decrement, await, and new object expressions can be used as a statement	Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests	C:\Projects\Conectors\omega-marketplaceconnector-autoscout\test\MarketplaceConnectors.Autoscout.Tests\AutoscoutSubmitPricesTest_L0.cs	251	
