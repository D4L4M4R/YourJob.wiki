[Fact]
public void GetMarketplaceRestrictions_WithContext_ShouldReturnRestrictionsFromDb()
{
	// Arrange
	var mkId = "MK1";
	var owner = "ES";
	var encryptedMkId = Encrypter.Encrypt(mkId);

	using var context = new SQLContext(CreateOptions());
	context.Database.OpenConnection();
	context.Database.EnsureCreated();

	// Simulamos entidades mínimas necesarias
	var restriction = new CarMarketplaceFieldTypeRestrictionSQL
	{
		FieldTypeRestriction = new FieldTypeRestrictionSQL
		{
			Code = "CODE1",
			Description = "Description1"
		},
		Required = true,
		CustomAttributes = "attr1, attr2",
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
	result.Should().NotBeNull();
	result.Should().ContainKey(mkId);
	result[mkId].Should().HaveCount(1);
	result[mkId].First().Code.Should().Be("CODE1");
	result[mkId].First().Name.Should().Be("Description1");
	result[mkId].First().Required.Should().BeTrue();
	result[mkId].First().CustomAttributes.Should().Contain("attr1").And.Contain("attr2");
}
