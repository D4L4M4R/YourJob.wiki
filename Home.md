Estoy haciendo este validator:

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

En el repositorio tengo esta función:

public async Task<CampaignSQL> GetByIdAndOwner(string id, List<string> owners, bool omegaId = false, string owner = "")

Necesito añadir en el validador una validación que llame al repositorio y verifique que el omegaId pertenece a una campaña haciendo la siguiente llamada:

campaignSQL = await _campaignRepository.GetByIdAndOwner(omegaId, null, true, "");