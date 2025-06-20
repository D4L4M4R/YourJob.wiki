using Ald.Omega.Dispatcher.Domain;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;

namespace RepositorySQLServerTest.Factory
{
    [ExcludeFromCodeCoverage]
    public static class CarMarketplaceFactory
    {
        /// <summary>
        /// Crea un CarMarketplace limpio, sin delegaciones, ideal para inicialización controlada
        /// </summary>
        public static CarMarketplaceSQL NewCarMarketplaceWithoutDelegations(int id = 1)
        {
            return new CarMarketplaceSQL("Test Marketplace " + id, "TestType", id);
        }

        /// <summary>
        /// Crea un CarMarketplace con una delegación preconfigurada (útil si quieres un caso completo ya montado)
        /// </summary>
        public static CarMarketplaceSQL NewCarMarketplaceWithDelegation(int id = 1, string marketplaceId = "MK1")
        {
            var marketplace = new CarMarketplaceSQL("Marketplace " + id, "Type" + id, id);

            marketplace.AddDelegation(
                name: "Delegación " + id,
                apiUrl: "https://api.marketplace.test/" + id,
                marketplaceId: marketplaceId,
                recomendedBrowseNodes: "NodeA,NodeB",
                logoUrl: "https://logo.test/" + id,
                restrictions: new List<CarMarketplaceFieldTypeRestrictionData>()
            );

            return marketplace;
        }
    }
}
