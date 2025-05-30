Tengo este validator:

    public class CampaignNoteCreateCommandValidator : AbstractValidator<CampaignNoteCreateCommand>
    {
        public CampaignNoteCreateCommandValidator(ICampaignRepository campaignRepository)
        {
            RuleFor(x => x.CampaignId)
                .NotEmpty()
                .WithErrorCode("CampaignId")
                .WithMessage("The 'CampaignId' is required")
                .MustAsync(async (campaignId, cancellation) =>
                {
                    var campaign = await campaignRepository.GetByIdAndOwner(campaignId, null, true, "");
                    return campaign != null;
                })
                .WithErrorCode("CampaignNotFound")
                .WithMessage("The campaign does not exist");

            RuleFor(x => x.Content)
                .NotEmpty()
                .WithErrorCode("Content")
                .WithMessage("The 'Content' is required");

            RuleFor(x => x.User)
                .NotEmpty()
                .WithErrorCode("User")
                .WithMessage("The 'User' is required");
        }
    }

Que usa este command:

    [Serializable]
    public class CampaignNoteCreateCommand
    {
        /// <summary>
        /// Is personal content
        /// </summary>
        public bool IsPersonal { get; internal set; }

        /// <summary>
        /// Content of the notes
        /// </summary>
        public string Content { get; internal set; }

        /// <summary>
        /// CampaignId
        /// </summary>
        public string CampaignId { get; internal set; }

        /// <summary>
        /// Owner user
        /// </summary>
        public string User { get; internal set; }

        /// <summary>
        /// CountryCode
        /// </summary>
        public string CountryCode { get; internal set; }

        public CampaignNoteCreateCommand(bool isPersonal, string content, string campaignId, string user, string countryCode)
        {
            IsPersonal = isPersonal;
            Content = HttpUtility.HtmlEncode(content);
            CampaignId = campaignId;
            User = user;
            CountryCode = countryCode;
        }
    }

Al cual he añadido recientemente CountryCode.

Necesito que en el validator, en el primer RuleFor, en la línea:

var campaign = await campaignRepository.GetByIdAndOwner(campaignId, null, true, "");

poder pasarle el valor de CountryCode en el último parámetro en lugar del "" del final