namespace Ald.Omega.Dispatcher.Application.CampaignPIMImages
{
    public class UpdateMarketplaceImagesCommandHandler : IRequestHandler<UpdateMarketplaceImagesCommand, CommandResult<UpdateMarketplaceImagesResult>>
    {
        public Task<CommandResult<UpdateMarketplaceImagesResult>> Handle(UpdateMarketplaceImagesCommand request, CancellationToken cancellationToken)
        {
            throw new NotImplementedException();
        }
    }
}

namespace Ald.Omega.Dispatcher.Application.CampaignPIMImages
{
    public record UpdateMarketplaceImagesResult(UpdateResult Result, Dictionary<string, List<int>> OperationIds);

    public class UpdateMarketplaceImagesCommand(string MarketplaceId, SimplyCampaignSQL SimplyCampaignSQL, ImageModelModificationDTO Images)
    {
                
    }
}

namespace Ald.Omega.Dispatcher.Application.CampaignPIMImages
{
    public record UpdateMarketplaceImagesResult(UpdateResult Result, Dictionary<string, List<int>> OperationIds);

    public class UpdateMarketplaceImagesCommand(string MarketplaceId, SimplyCampaignSQL SimplyCampaignSQL, ImageModelModificationDTO Images)
    {
                
    }
}


Por qué me da este error en la clase UpdateMarketplaceImagesCommandHandler?

Severity	Code	Description	Project	File	Line	Suppression State
Error (active)	CS0311	The type 'Ald.Omega.Dispatcher.Application.CampaignPIMImages.UpdateMarketplaceImagesCommand' cannot be used as type parameter 'TRequest' in the generic type or method 'IRequestHandler<TRequest, TResponse>'. There is no implicit reference conversion from 'Ald.Omega.Dispatcher.Application.CampaignPIMImages.UpdateMarketplaceImagesCommand' to 'MediatR.IRequest<Ald.Omega.Dispatcher.Application.Commands.CommandResult<Ald.Omega.Dispatcher.Application.CampaignPIMImages.UpdateMarketplaceImagesResult>>'.	Ald.Omega.Dispatcher.Application	C:\Projects\Omega-API\Plasma2API\Ald.Omega.Dispatcher.Application\CampaignPIMImages\UpdateMarketplaceImagesCommandHandler.cs	12	
