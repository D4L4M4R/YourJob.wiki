[Fact]
public void GetMarketplaceRestrictions_WithContext_ShouldHandleNullCustomAttributes()
{
	// Arrange
	var mkId = "MK_NULL";
	var owner = "ES";
	var encryptedMkId = Encrypter.Encrypt(mkId);

	using var context = new SQLContext(CreateOptions());
	context.Database.OpenConnection();
	context.Database.EnsureCreated();

	var restriction = new CarMarketplaceFieldTypeRestrictionSQL
	{
		FieldTypeRestriction = new FieldTypeRestrictionSQL
		{
			Code = "NULLCODE",
			Description = "Null Description"
		},
		Required = true,
		CustomAttributes = null, // <- lo importante
		MarketplaceDelegationSQL = new MarketplaceDelegationSQL
		{
			MarketplaceId = encryptedMkId,
			CountryDelegation = new List<CountryDelegationSQL>
			{
				new CountryDelegationSQL
				{
					Owner = new OwnerSQL
					{
						CountryCode = owner
					}
				}
			}
		}
	};

	context.CarMarketplaceFieldTypeRestriction.Add(restriction);
	context.SaveChanges();

	// Act
	var result = marketplaceDelegationRepository.GetMarketplaceRestrictions_WithContext(new List<string> { mkId }, owner, context);

	// Assert
	result.Should().ContainKey(mkId);
	var view = result[mkId].First();
	view.Code.Should().Be("NULLCODE");
	view.CustomAttributes.Should().NotBeNull(); // debería ser lista vacía
	view.CustomAttributes.Should().BeEmpty();
}
