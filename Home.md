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

public class CampaignsErroredSolvingCommandValidatorTests
{
    [Fact]
    public void Should_Have_Error_When_CountryCode_Is_Empty()
    {
        var command = new CampaignsErroredSolvingCommand(new List<CampaignErroredRequestData>
        {
            new CampaignErroredRequestData { Id = 1, MarketplaceId = "Mk1", Error = "CancelError" }
        }, "");

        var validator = new CampaignsErroredSolvingCommandValidator();
        var result = validator.TestValidate(command);

        result.ShouldHaveValidationErrorFor(x => x.CountryCode);
    }
}
