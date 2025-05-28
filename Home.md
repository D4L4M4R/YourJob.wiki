using Ald.MasterDataServices;
using Ald.Omega.Dispatcher.Application.Campaigns;
using Ald.Omega.Dispatcher.Application.Services;
using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.CampaignService;
using Ald.Omega.Dispatcher.Domain.Enums;
using Infrastructure;
using Infrastructure.Exceptions;
using MasterDataCosmosDBService.Exceptions;
using MediatR;
using Microsoft.Extensions.Caching.Memory;
using Moq;
using Omega.Business.Base.Enums;
using Omega.Business.Enums;
using Omega.Business.Filters;
using Omega.Business.Models.Campaign;
using Omega.Business.Validation;
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;
using Xunit;

namespace Ald.Omega.Dispatcher.Application.Tests
{
    public class CampaignValidationServiceTest_L0
    {
        private readonly Mock<IOwnerRepository> _ownerRepository;
        private readonly Mock<IPlasmaLogger> _plasmaLogger;
        private readonly Mock<ICountryDelegationRepository> _countryDelegationRepository;
        private readonly Mock<IMemoryCache> _cache;
        private readonly Mock<IPartnerService> _partnerService;
        private readonly Mock<IMasterDataService> _masterDataService;
        private readonly Mock<IMediator> _mediator;
        private readonly CampaignValidationService _service;

        public CampaignValidationServiceTest_L0()
        {
            _ownerRepository = new Mock<IOwnerRepository>();
            _plasmaLogger = new Mock<IPlasmaLogger>();
            _countryDelegationRepository = new Mock<ICountryDelegationRepository>();
            _cache = new Mock<IMemoryCache>();
            _partnerService = new Mock<IPartnerService>();
            _masterDataService = new Mock<IMasterDataService>();
            _mediator = new Mock<IMediator>();

            _service = new CampaignValidationService(
                _ownerRepository.Object,
                _plasmaLogger.Object,
                _countryDelegationRepository.Object,
                _cache.Object,
                _partnerService.Object,
                _masterDataService.Object,
                _mediator.Object);
        }

        [Fact]
        public async Task ValidateMarketplaceIdsAsync_ShouldLogErrorAndAddToPrimaryError_WhenMainDelegationNotFound()
        {
            // Arrange
            var primaryErrors = new List<string>();
            var secondaryErrors = new List<string>();
            var countryDelegations = new List<CountryDelegationSecurityData>();

            _countryDelegationRepository.Setup(x => x.GetCountryDelegationByMarketplaceId("MKT1", "ES", true)).Returns((CountryDelegationSecurityData)null);
            _partnerService.Setup(x => x.GetPartnerTenant("MKT1")).ReturnsAsync("TenantMKT1");

            object dummy;
            _cache.Setup(x => x.TryGetValue(It.IsAny<object>(), out dummy)).Returns(false);
            _cache.Setup(x => x.Set(It.IsAny<object>(), It.IsAny<object>(), It.IsAny<MemoryCacheEntryOptions>()));

            // Act
            var (delegations, errors) = await _service.ValidateMarketplaceIdsAsync("MKT1", "ES", "owner", null, null, null);

            // Assert
            Assert.Single(errors.PrimaryErrors);
            Assert.Equal("MarketplaceId 'MKT1' not valid for this country ES", errors.PrimaryErrors[0]);
        }
    }
}
