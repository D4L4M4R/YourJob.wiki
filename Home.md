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


using FluentValidation;

// BASE COMÚN ÚNICA
public abstract class MarketplaceMetadataCommonValidator<T> : AbstractValidator<T>
    where T : DeleteMarketplaceMetadataCommand
{
    protected MarketplaceMetadataCommonValidator()
    {
        // ints no anulables: valida que sean > 0 (más útil que NotNull)
        RuleFor(i => i.CampaignGroupId)
            .GreaterThan(0)
            .WithErrorCode("CampaignGroupId")
            .WithMessage("CampaignGroupId must be included");

        RuleFor(i => i.CampaignId)
            .GreaterThan(0)
            .WithErrorCode("CampaignId")
            .WithMessage("CampaignId must be included");

        RuleFor(i => i.OmegaId)
            .NotEmpty()
            .WithErrorCode("OmegaId")
            .WithMessage("OmegaId must be included");

        RuleFor(i => i.OwnerCountryCode)
            .NotEmpty()
            .WithErrorCode("OwnerCountryCode")
            .WithMessage("OwnerCountryCode must be included");

        RuleFor(i => i.MarketplaceId)
            .NotEmpty()
            .WithErrorCode("MarketplaceId")
            .WithMessage("MarketplaceId must be included");
    }
}

// DELETE: solo hereda de la base
public class DeleteMarketplaceMetadataCommandValidator
    : MarketplaceMetadataCommonValidator<DeleteMarketplaceMetadataCommand>
{
    public DeleteMarketplaceMetadataCommandValidator() { }
}

// UPDATE: hereda de la base + añade sus reglas
public class UpdateMarketplaceMetadataCommandValidator
    : MarketplaceMetadataCommonValidator<UpdateMarketplaceMetadataCommand>
{
    public UpdateMarketplaceMetadataCommandValidator()
    {
        RuleFor(i => i.MetadataCustomization)
            .NotNull()
            .WithErrorCode("MetadataDictionary")
            .WithMessage("MetadataDictionary must be included");

        RuleFor(i => i.MetadataCustomization)
            .Must(x => x?.Count > 0)
            .When(p => p != null)
            .WithErrorCode("MetadataDictionary")
            .WithMessage("MetadataDictionary should be almost one");

        RuleForEach(i => i.MetadataCustomization)
            .Must(p => Enum.IsDefined(typeof(MetadataModificationProperty.MetadataProperty), p.Key))
            .When(p => p != null)
            .WithErrorCode("MetadataDictionary")
            .WithMessage("Metadata property key must be exists in dictionary");
    }
}
