using Ald.Omega.Dispatcher.Domain;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;

namespace RepositorySQLServerTest.Factory
{
    [ExcludeFromCodeCoverage]
    public static class CarMarketplaceFactory
    {
        public static CarMarketplaceSQL NewCarMarketplace(int id = 1)
        {
            // MarketplaceId cifrado simulado (en la app real se cifra, aquí puedes usar directamente un valor visible)
            var marketplaceId = "ENC123";

            var carMarketplace = new CarMarketplaceSQL("Test Marketplace", "Generic")
            {
                Id = id
            };

            carMarketplace.AddDelegation(
                name: "DelegaciónTest",
                apiUrl: "https://api.marketplace.test",
                marketplaceId: marketplaceId,
                recomendedBrowseNodes: "NodeA,NodeB",
                logoUrl: "https://logo.test",
                restrictions: new List<CarMarketplaceFieldTypeRestrictionData>()
            );

            return carMarketplace;
        }

        public static CarMarketplaceSQL NewCarMarketplaceWithoutDelegations(int id = 2)
        {
            return new CarMarketplaceSQL("Marketplace Sin Delegaciones", "TypeTest", id);
        }
    }
}
