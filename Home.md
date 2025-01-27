Tengo un test en C# con lo siguiente:

Mock<ICampaignPricingService> _campaignPricingService;


_campaignPricingService.Setup(p => p.ValidateCustomizationPricings(It.IsAny<List<SimplyCampaignGroupCountryDelegation>>(), It.IsAny<List<PricingCampaignModel>>(), It.IsAny<List<SalePriceModel>>(), It.IsAny<List<LoanPriceModel>>(), It.IsAny<string>(), It.IsAny<List<string>>(), It.IsAny<string>())).Returns(new ValidationResultObject()
{
	Result = true
});

Y esta es la interface:

public interface ICampaignPricingService {
	ValidationResultObject ValidateCustomizationPricings(List<SimplyCampaignSQL.SimplyCampaignGroupCountryDelegation> campaignGroupCountryDelegations, List<PricingCampaignModel> pricingCampaignModels, List<SalePriceModel> salePriceModels, List<LoanPriceModel> loanPriceModels, string marketplaceId, List<string> secondaryMarketplaces, string conditionType = null);
}


Ahora estoy haciendo otro test que tiene lo siguiente:

Mock<ICampaignImagesService> _campaignImagesService;

esta es la interface:

public interface ICampaignImagesService {
	Task<bool> ValidateCustomizationImages(ImageModelModificationDTO images, Dictionary<string, List<string>> errorDescription, bool creation = false);
}


Y quiero hacer el correspondiente:

_campaignImagesService.Setup