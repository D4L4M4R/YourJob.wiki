using FluentValidation;

public class CampaignsErroredSolvingCommandValidator : AbstractValidator<CampaignsErroredSolvingCommand>
{
    public CampaignsErroredSolvingCommandValidator()
    {
        RuleFor(x => x.ErroredRequestData)
            .NotNull()
            .WithMessage("'ErroredRequestData' cannot be null.")
            .NotEmpty()
            .WithMessage("'ErroredRequestData' cannot be empty.");

        RuleForEach(x => x.ErroredRequestData).ChildRules(request =>
        {
            request.RuleFor(x => x.Id)
                .GreaterThan(0)
                .WithMessage("Request Id must be greater than 0.");

            request.RuleFor(x => x.MarketplaceId)
                .NotEmpty()
                .WithMessage("MarketplaceId cannot be null or empty.");

            request.RuleFor(x => x.Error)
                .Must(BeAValidErrorType)
                .WithMessage("'{PropertyValue}' is not a valid error type.");
        });

        RuleFor(x => x.CountryCode)
            .NotEmpty()
            .WithMessage("'CountryCode' cannot be null or empty.");
    }

    private bool BeAValidErrorType(string error)
    {
        return Enum.TryParse<RequestErrorTypeEnum>(error, ignoreCase: false, out _);
    }
}
