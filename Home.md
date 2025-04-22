_mkDelegationRepository = new Mock<IMarketplaceDelegationRepository>();

var restrictionsDict = new Dictionary<string, IEnumerable<Domain.Views.RestrictionView>>
{
    {
        "LDA", new List<Domain.Views.RestrictionView>
        {
            new Domain.Views.RestrictionView
            {
                MarketplaceId = "LDA",
                Name = FieldTypeRestrictionValuesEnum.location,
                Required = true
            }
        }
    }
};

_mkDelegationRepository.Setup(x => x.GetMarketplaceRestrictions(It.IsAny<List<string>>(), It.IsAny<string>()))
                       .Returns(restrictionsDict);

_metadataCommandValidator = new MetadataCommandValidator(_mkDelegationRepository.Object);








[InlineData("Location", "The field 'Location' is required.", false, null, null, "EUR", 0, "2021-01-01T00:00:00.0000000Z", 0, "KM", 0, null, "New", "New", null, null, null, "", null, "es-ES", null, null, "desc", "title", null, null, "Car", "ES")]

[InlineData(null, null, true, null, null, "EUR", 0, "2021-01-01T00:00:00.0000000Z", 0, "KM", 0, null, "New", "New", null, null, null, "MADRID", null, "es-ES", null, null, "desc", "title", null, null, "Car", "ES")]
