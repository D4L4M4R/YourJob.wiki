		[Theory]
		[InlineData(1, 1, "", "", "", "", "", 4 )] /*marketplaceId is not mandatory*/
		[InlineData(1, 1, null, null, null, null, null, 4)]
		[InlineData(1, 1, "name", "", "", "", "",3)]
		[InlineData(1, 1, "name", "apiUrl", "", "", "", 2)]
		[InlineData(1, 1, "name", "apiUrl", "marketplaceId", "", "" , 2)]
		[InlineData(1, 1, "name", "apiUrl", "marketplaceId", "recomendedBrowseNodes", "", 1)]
		[InlineData(1, 1, "", "", "", "", "logoUrl", 3)]
		public void MarketplaceDelegationCreationCommand_WithValidateCommand_ShouldReturnErrors(int carMarketplaceId, int marketplaceDelegationId, string name, string apiUrl, string marketplaceId, string recomendedBrowseNodes, string logoUrl, int count)
		{
			//Arrange	
			var validatorUpdate = new MarketplaceDelegationUpdateCommandValidator();
			var commandUpdate = new MarketplaceDelegationUpdateCommand(carMarketplaceId, marketplaceDelegationId, name, apiUrl, marketplaceId, recomendedBrowseNodes, logoUrl);
			var validatorCreation = new MarketplaceDelegationCreationCommandValidator();

			//Act 
			var result = validatorUpdate.Validate(commandUpdate);
			var result2 = validatorCreation.Validate(new MarketplaceDelegationCreationCommand(carMarketplaceId, name, apiUrl, marketplaceId, recomendedBrowseNodes, logoUrl));
			
			//Assert 
			result.Errors.Should().HaveCount(count);
			result2.Errors.Should().HaveCount(count);


		}

Cómo puedo hacer para añadir el parámetro:

List<RestrictionView> Restrictions

Siendo RestrictionView:

    public class RestrictionView
    {
        public int Code { get; set; }
        public string Name { get; set; }
    }