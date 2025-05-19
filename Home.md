using Ald.Omega.Dispatcher.Application.Campaigns.CampaignCommands;
using FluentValidation;
using RepositorySQLServer.Repositories;

namespace Ald.Omega.Dispatcher.Application.Campaigns.CampaignValidation
{
    public class CampaignNoteCreateCommandValidator : AbstractValidator<CampaignNoteCreateCommand>
    {
        public CampaignNoteCreateCommandValidator(ICampaignRepository campaignRepository)
        {
            RuleFor(x => x.CampaignId)
                .NotEmpty()
                .WithErrorCode("CampaignId")
                .WithMessage("The 'CampaignId' is required");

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
}

public async Task<CampaignSQL> GetByIdAndOwner(string id, List<string> owners, bool omegaId = false, string owner = "")

campaignSQL = await _campaignRepository.GetByIdAndOwner(omegaId, null, true, owner);