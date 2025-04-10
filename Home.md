public class CampaignCommandValidator : AbstractValidator<CampaignCommand>
{
    public CampaignCommandValidator()
    {
        RuleFor(x => x.CampaignStatus)
            .Must(BeAValidErrorStatus)
            .When(x => !string.IsNullOrWhiteSpace(x.CampaignStatus))
            .WithMessage("El estado '{PropertyValue}' no es válido.")
            .WithErrorCode("CampaignStatus");
    }

    private bool BeAValidErrorStatus(string campaignStatus)
    {
        var validErrorStatuses = new[]
        {
            CampaignStatusEnum.CancelError.ToString(),
            CampaignStatusEnum.PublishingError.ToString(),
            "SoldWithError"
        };

        return validErrorStatuses.Contains(campaignStatus, StringComparer.OrdinalIgnoreCase);
    }
}
