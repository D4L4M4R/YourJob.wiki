MarketplaceMetadataCommonValidator<T> : AbstractValidator<T> where T : DeleteMarketplaceMetadataCommand

// QUEDA IGUAL
public class DeleteMarketplaceMetadataCommand : IRequest<CommandResult<UpdateMarketplaceMetadataResult>>
{
    public DeleteMarketplaceMetadataCommand(
        string marketplaceId,
        int campaignId,
        int campaignGroupId,
        string ownerCountryCode,
        string omegaId,
        string user,
        bool draft)
    {
        MarketplaceId = marketplaceId;
        CampaignGroupId = campaignGroupId;
        CampaignId = campaignId;
        OwnerCountryCode = ownerCountryCode;
        OmegaId = omegaId;
        User = user;
        Draft = draft;
    }

    public string MarketplaceId { get; set; }
    public bool Draft { get; set; }
    public int CampaignGroupId { get; set; }
    public int CampaignId { get; set; }
    public string OmegaId { get; set; }
    public string OwnerCountryCode { get; set; }
    public string User { get; set; }
}

// 👉 UPDATE AHORA HEREDA DE DELETE
public class UpdateMarketplaceMetadataCommand
    : DeleteMarketplaceMetadataCommand, IRequest<CommandResult<UpdateMarketplaceMetadataResult>>
{
    public UpdateMarketplaceMetadataCommand(
        string marketplaceId,
        Campaign campaignCosmos,
        int campaignId,
        int campaignGroupId,
        string ownerCountryCode,
        string omegaId,
        List<MetadataModificationProperty> metadataCustomization,
        List<MetadataModificationProperty> currentModel,
        string user = null,
        bool draft = false)
        : base(marketplaceId, campaignId, campaignGroupId, ownerCountryCode, omegaId, user, draft)
    {
        CampaignCosmos = campaignCosmos;
        MetadataCustomization = metadataCustomization;
        CurrentModel = currentModel;
    }

    public List<MetadataModificationProperty> MetadataCustomization { get; set; }
    public List<MetadataModificationProperty> CurrentModel { get; set; }
    public Campaign CampaignCosmos { get; set; }
}
