using FluentValidation;

// Base para DELETE
public abstract class DeleteMarketplaceMetadataCommonValidatorBase
    : AbstractValidator<DeleteMarketplaceMetadataCommand>
{
    protected DeleteMarketplaceMetadataCommonValidatorBase()
    {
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

public class DeleteMarketplaceMetadataCommandValidator
    : DeleteMarketplaceMetadataCommonValidatorBase
{
    public DeleteMarketplaceMetadataCommandValidator() { }
}

// Base para UPDATE
public abstract class UpdateMarketplaceMetadataCommonValidatorBase
    : AbstractValidator<UpdateMarketplaceMetadataCommand>
{
    protected UpdateMarketplaceMetadataCommonValidatorBase()
    {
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

public class UpdateMarketplaceMetadataCommandValidator
    : UpdateMarketplaceMetadataCommonValidatorBase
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
