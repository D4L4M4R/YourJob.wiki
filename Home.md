        [Theory]
        [MemberData(nameof(GetMarketplaceDelegationDataFor_MarketplaceDelegationCreationCommand_WithValidateCommand))]
        public void MarketplaceDelegationCreationCommand_WithInvalidRestrictions_ShouldReturnErrors(int carMarketplaceId, int marketplaceDelegationId, string name, string apiUrl, string marketplaceId, string recomendedBrowseNodes, string logoUrl, List<RestrictionView> restrictions, string errorCode)
        {
            //Arrange	
            var validatorUpdate = new MarketplaceDelegationUpdateCommandValidator();
            var commandUpdate = new MarketplaceDelegationUpdateCommand(carMarketplaceId, marketplaceDelegationId, name, apiUrl, marketplaceId, recomendedBrowseNodes, logoUrl, restrictions);
            var validatorCreation = new MarketplaceDelegationCreationCommandValidator();

            //Act 
            var result = validatorUpdate.Validate(commandUpdate);
            var result2 = validatorCreation.Validate(new MarketplaceDelegationCreationCommand(carMarketplaceId, name, apiUrl, marketplaceId, recomendedBrowseNodes, logoUrl, restrictions));

            //Assert 
        }

Y quiero acceder en el assert a los ErrorCode para comprobar que coinciden con el parámetro que estoy obteniendo en el test