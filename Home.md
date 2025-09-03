Necesito hacer lo mismo para estos dos validators:

    public class DeleteMarketplaceMetadataCommandValidator : AbstractValidator<DeleteMarketplaceMetadataCommand>
    {
        /// <summary>
        /// Constructor
        /// </summary>        
        public DeleteMarketplaceMetadataCommandValidator()
        {
            RuleFor(i => i.CampaignGroupId)
                .NotNull()
                .WithErrorCode("CampaignGroupId")
                .WithMessage("CampaignGroupId must be included");
            RuleFor(i => i.CampaignId)
                .NotNull()
                .WithErrorCode("CampaignId")
                .WithMessage("CampaignId must be included");
            RuleFor(i => i.OmegaId)
                .NotNull()
                .WithErrorCode("OmegaId")
                .WithMessage("OmegaId must be included");
            RuleFor(i => i.OwnerCountryCode)
                .NotNull()
                .WithErrorCode("OwnerCountryCode")
                .WithMessage("OwnerCountryCode must be included");

            RuleFor(i => i.MarketplaceId)
                .NotNull()
                .WithErrorCode("MarketplaceId")
                .WithMessage("MarketplaceId must be included");

        }
    }


    public class UpdateMarketplaceMetadataCommandValidator : AbstractValidator<UpdateMarketplaceMetadataCommand>
    {
        public UpdateMarketplaceMetadataCommandValidator()
        {
            RuleFor(i => i.CampaignGroupId)
                .NotNull()
                .WithErrorCode("CampaignGroupId")
                .WithMessage("CampaignGroupId must be included");
            RuleFor(i => i.CampaignId)
                .NotNull()
                .WithErrorCode("CampaignId")
                .WithMessage("CampaignId must be included");
            RuleFor(i => i.OmegaId)
                .NotNull()
                .WithErrorCode("OmegaId")
                .WithMessage("OmegaId must be included");
            RuleFor(i => i.OwnerCountryCode)
                .NotNull()
                .WithErrorCode("OwnerCountryCode")
                .WithMessage("OwnerCountryCode must be included");

            RuleFor(i => i.MarketplaceId)
                .NotNull()
                .WithErrorCode("MarketplaceId")
                .WithMessage("MarketplaceId must be included");

            RuleFor(i => i.MetadataCustomization)
                .NotNull()
                .WithErrorCode("MetadataDictionary")
                .WithMessage("MetadataDictionary must be included");

            RuleFor(i => i.MetadataCustomization)
				.Must(x=> x?.Count>0)
			    .When(p => p != null)
				.WithErrorCode("MetadataDictionary")
                .WithMessage("MetadataDictionary should be almost one");

            RuleForEach(i => i.MetadataCustomization)
                .Must(p => Enum.IsDefined(typeof(MetadataModificationProperty.MetadataProperty), p.Key))
                .When(p=>p!=null)
                .WithErrorCode("MetadataDictionary")
                .WithMessage("Metadata property key must be exists in dictionary");
        }
    }

Estas son las clases que usan:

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

y

    public record UpdateMarketplaceMetadataResult(UpdateResult Result, Dictionary<string, List<int>> OperationIds);

    public class UpdateMarketplaceMetadataCommand : IRequest<CommandResult<UpdateMarketplaceMetadataResult>>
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
            string user=null,
            bool draft=false)
        {
            MarketplaceId = marketplaceId;
            MetadataCustomization = metadataCustomization;
            CampaignGroupId = campaignGroupId;
            CampaignId = campaignId;
            OwnerCountryCode = ownerCountryCode;
            OmegaId = omegaId;
            CampaignCosmos = campaignCosmos;
            CurrentModel = currentModel;
            User = user;
            Draft = draft;
        }
        public string MarketplaceId { get; set; }

        public List<MetadataModificationProperty> MetadataCustomization { get; set; }

        public List<MetadataModificationProperty> CurrentModel { get; set; }

        public int CampaignGroupId { get; set; }
        public int CampaignId { get; set; }
        public string OmegaId { get; set; }
        public string OwnerCountryCode { get; set; }
        public string User { get; set; }
        public Campaign CampaignCosmos { get; set; }

        public bool Draft { get; set; }
        
        
    }