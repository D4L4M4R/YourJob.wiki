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
