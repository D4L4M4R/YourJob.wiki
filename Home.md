Tengo un test en el que hago esto:

Ald.OmegaAdmin.Business.Model.MarketplaceDelegation marketplaceDelegation = await GetMarketplaceDelegation();
MarketplaceDelegationDetail marketplaceDelegationDetail = new MarketplaceDelegationDetail();
marketplaceDelegationDetail = (MarketplaceDelegationDetail)marketplaceDelegation;

Ald.OmegaAdmin.Business.Model.MarketplaceDelegation está en un paquete Nuget y MarketplaceDelegationDetail hereda de él así:

namespace Ald.Omega.Dispatcher.Domain.Views
{
    public class MarketplaceDelegationDetail : MarketplaceDelegation
    {
        public List<RestrictionView> Restrictions { get; set; }
    }
}

pero me está dando este error:

Message: 
  System.InvalidCastException : Unable to cast object of type 'Ald.OmegaAdmin.Business.Model.MarketplaceDelegation' to type 'Ald.Omega.Dispatcher.Domain.Views.MarketplaceDelegationDetail'.
