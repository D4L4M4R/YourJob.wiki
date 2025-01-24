public class ImageModelModificationDTO
{
    [Required]
    public List<ImageModelCreationDTO> Images { get; set; }

    public List<ImageModelCreationDTO> OtherImages { get; set; }
}

public class UpdateMarketplaceImagesCommand(string marketplaceId, SimplyCampaignSQL campaignSQL, ImageModelModificationDTO images) : IRequest<CommandResult<UpdateMarketplaceImagesResult>>
{
    public string MarketplaceId { get; set; } = marketplaceId;
    public ImageModelModificationDTO Images = images;
    public SimplyCampaignSQL CampaignSQL { get; set; } = campaignSQL;
}

    public class UpdateMarketplaceImagesCommandValidator : AbstractValidator<UpdateMarketplaceImagesCommand>
    {
        public UpdateMarketplaceImagesCommandValidator()
        {
            RuleFor(i => i.CampaignSQL)
                .NotNull()
                .WithErrorCode("CampaignSQL")
                .WithMessage("CampaignSQL must be included");

            RuleFor(i => i.MarketplaceId)
                .NotNull()
                .WithErrorCode("MarketplaceId")
                .WithMessage("MarketplaceId must be included");

        }
    }