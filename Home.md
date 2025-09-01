using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Models;
using Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Services;
using FluentAssertions;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using Xunit;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Tests.Services
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class CampaignService_GetPutPayload_Tests
    {
        private readonly CampaignService _sut = new CampaignService();

        // Ajusta estos tipos si en tu modelo tienen otros nombres
        private sealed class DummyPrices { }
        private sealed class DummyLeasingOffers { }

        [Fact]
        public void GetPutPayload_WhenAnyArgumentIsNull_ShouldReturnNull()
        {
            var omega = new AutoscoutListing();
            var remote = new AutoscoutListing();

            _sut.GetPutPayload(null, remote, completePut: true).Should().BeNull();
            _sut.GetPutPayload(omega, null, completePut: true).Should().BeNull();
            _sut.GetPutPayload(null, null, completePut: false).Should().BeNull();
        }

        [Fact]
        public void GetPutPayload_WhenCompletePutTrue_ShouldOverrideOmegaWithRemoteAndReturnOmega()
        {
            // arrange
            var omega = new AutoscoutListing
            {
                Prices = new DummyPrices(),           // valores iniciales que serán reemplazados
                LeasingOffers = new DummyLeasingOffers(),
                Images = new List<Guid> { Guid.NewGuid() }
            };

            var remote = new AutoscoutListing
            {
                Prices = new DummyPrices(),           // valores que deben sobrescribir a omega
                LeasingOffers = new DummyLeasingOffers(),
                Images = new List<Guid> { Guid.NewGuid(), Guid.NewGuid() }
            };

            // act
            var result = _sut.GetPutPayload(omega, remote, completePut: true);

            // assert: devuelve la MISMA instancia de omega
            result.Should().BeSameAs(omega);

            // omega debe haber sido sobrescrito con los valores de remote
            ReferenceEquals(omega.Prices, remote.Prices).Should().BeTrue("Prices must be copied from remote to omega");
            ReferenceEquals(omega.LeasingOffers, remote.LeasingOffers).Should().BeTrue("LeasingOffers must be copied from remote to omega");
            omega.Images.Should().BeEquivalentTo(remote.Images, "Images must be copied from remote to omega");
        }

        [Fact]
        public void GetPutPayload_WhenCompletePutFalse_ShouldCopyFromOmegaIntoRemoteAndReturnRemote()
        {
            // arrange
            var originalRemoteImages = new List<Guid> { Guid.NewGuid(), Guid.NewGuid(), Guid.NewGuid() };

            var omega = new AutoscoutListing
            {
                Prices = new DummyPrices(),          // estos deben copiarse a remote
                LeasingOffers = new DummyLeasingOffers(),
                Images = new List<Guid> { Guid.NewGuid() } // no se usan en el else actual
            };

            var remote = new AutoscoutListing
            {
                Prices = new DummyPrices(),
                LeasingOffers = new DummyLeasingOffers(),
                Images = new List<Guid>(originalRemoteImages) // debe mantenerse igual
            };

            // act
            var result = _sut.GetPutPayload(omega, remote, completePut: false);

            // assert: devuelve la MISMA instancia de remote
            result.Should().BeSameAs(remote);

            // remote debe haber recibido Prices/LeasingOffers desde omega
            ReferenceEquals(remote.Prices, omega.Prices).Should().BeTrue("Prices must be copied from omega to remote");
            ReferenceEquals(remote.LeasingOffers, omega.LeasingOffers).Should().BeTrue("LeasingOffers must be copied from omega to remote");

            // las imágenes NO se tocan en este branch -> deben permanecer como estaban
            remote.Images.Should().BeEquivalentTo(originalRemoteImages, "Images should remain unchanged when completePut is false");
        }
    }
}
