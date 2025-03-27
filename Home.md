[Theory]
[MemberData(nameof(GetMarketplaceDelegationData))]
public void MarketplaceDelegationCreationCommand_WithValidateCommand_ShouldReturnErrors(
	int carMarketplaceId,
	int marketplaceDelegationId,
	string name,
	string apiUrl,
	string marketplaceId,
	string recomendedBrowseNodes,
	string logoUrl,
	List<RestrictionView> restrictions,
	int expectedErrorCount)
{
	//Arrange	
	var validatorUpdate = new MarketplaceDelegationUpdateCommandValidator();
	var commandUpdate = new MarketplaceDelegationUpdateCommand(carMarketplaceId, marketplaceDelegationId, name, apiUrl, marketplaceId, recomendedBrowseNodes, logoUrl, restrictions);
	var validatorCreation = new MarketplaceDelegationCreationCommandValidator();
	var commandCreation = new MarketplaceDelegationCreationCommand(carMarketplaceId, name, apiUrl, marketplaceId, recomendedBrowseNodes, logoUrl, restrictions);

	//Act 
	var result = validatorUpdate.Validate(commandUpdate);
	var result2 = validatorCreation.Validate(commandCreation);

	//Assert 
	result.Errors.Should().HaveCount(expectedErrorCount);
	result2.Errors.Should().HaveCount(expectedErrorCount);
}




public static IEnumerable<object[]> GetMarketplaceDelegationData()
{
	yield return new object[] { 1, 1, "", "", "", "", "", new List<RestrictionView>(), 4 };
	yield return new object[] { 1, 1, null, null, null, null, null, new List<RestrictionView>(), 4 };
	yield return new object[] { 1, 1, "name", "", "", "", "", new List<RestrictionView>(), 3 };
	yield return new object[] { 1, 1, "name", "apiUrl", "", "", "", new List<RestrictionView>(), 2 };
	yield return new object[] { 1, 1, "name", "apiUrl", "marketplaceId", "", "", new List<RestrictionView>(), 2 };
	yield return new object[] { 1, 1, "name", "apiUrl", "marketplaceId", "recomendedBrowseNodes", "", new List<RestrictionView>(), 1 };
	yield return new object[] { 1, 1, "", "", "", "", "logoUrl", new List<RestrictionView>(), 3 };
	
	// Ejemplo con restricciones reales
	yield return new object[] {
		1, 1, "name", "apiUrl", "marketplaceId", "nodes", "logo",
		new List<RestrictionView> {
			new RestrictionView { Code = 1, Name = "Valor1" },
			new RestrictionView { Code = 2, Name = "Valor2" }
		},
		0
	};
}
