using Ald.MasterDataServices;
using Ald.Omega.Dispatcher.Application.Services;
using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.PlasmaLogger;
using Ald.Omega.PlasmaLogger.Interfaces;
using MediatR;
using Microsoft.Extensions.Caching.Memory;
using Moq;
using RepositorySQLServer.Repositories;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Threading.Tasks;
using Xunit;

namespace Ald.Omega.Dispatcher.Application.Tests
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class CampaignValidationServiceTest_L0
    {
        private readonly Mock<IOwnerRepository> ownerRepository;
        private readonly Mock<IPlasmaLogger> plasmaLogger;
        private readonly Mock<ICountryDelegationRepository> countryDelegationRepository;
        private readonly Mock<IMemoryCache> cache;
        private readonly Mock<IPartnerService> partnerService;
        private readonly Mock<IMasterDataService> masterDataService;
        private readonly Mock<IMediator> mediator;
        private readonly CampaignValidationService _service;

        public CampaignValidationServiceTest_L0()
        {
            ownerRepository = new Mock<IOwnerRepository>();
            plasmaLogger = new Mock<IPlasmaLogger>();
            countryDelegationRepository = new Mock<ICountryDelegationRepository>();
            cache = new Mock<IMemoryCache>();
            partnerService = new Mock<IPartnerService>();
            masterDataService = new Mock<IMasterDataService>();
            mediator = new Mock<IMediator>();

            _service = new CampaignValidationService(
                ownerRepository.Object,
                plasmaLogger.Object,
                countryDelegationRepository.Object,
                cache.Object,
                partnerService.Object,
                masterDataService.Object,
                mediator.Object);
        }

        [Fact]
        public async Task ValidateMarketplaceIdsAsync_ShouldLogErrorAndAddToPrimaryError_WhenMainDelegationNotFound()
        {
            // Arrange
            var primaryErrors = new List<string>();
            var secondaryErrors = new List<string>();
            var countryDelegations = new List<CountryDelegationSecurityData>();

            countryDelegationRepository.Setup(x => x.GetCountryDelegationByMarketplaceId("MKT1", "ES", true)).Returns((CountryDelegationSecurityData)null);
            partnerService.Setup(x => x.GetPartnerTenant("MKT1")).ReturnsAsync("TenantMKT1");

            object dummy;
            cache.Setup(x => x.TryGetValue(It.IsAny<object>(), out dummy)).Returns(false);
            cache.Setup(x => x.Set(It.IsAny<object>(), It.IsAny<object>(), It.IsAny<MemoryCacheEntryOptions>()));

            // Act
            var (delegations, errors) = await _service.ValidateMarketplaceIdsAsync("MKT1", "ES", "owner", null, null, null);

            // Assert
            Assert.Single(errors.PrimaryErrors);
            Assert.Equal("MarketplaceId 'MKT1' not valid for this country ES", errors.PrimaryErrors[0]);
        }
    }
}



Message: 
System.NotSupportedException : Unsupported expression: x => x.Set<object>(It.IsAny<object>(), It.IsAny<object>(), It.IsAny<MemoryCacheEntryOptions>())
Extension methods (here: CacheExtensions.Set) may not be used in setup / verification expressions.

  Stack Trace: 
Guard.IsOverridable(MethodInfo method, Expression expression) line 87
MethodExpectation.ctor(LambdaExpression expression, MethodInfo method, IReadOnlyList`1 arguments, Boolean exactGenericTypeArguments, Boolean skipMatcherInitialization, Boolean allowNonOverridable) line 87
ExpressionExtensions.<Split>g__Split|5_0(Expression e, Expression& r, MethodExpectation& p, Boolean assignment, Boolean allowNonOverridableLastProperty) line 235
ExpressionExtensions.Split(LambdaExpression expression, Boolean allowNonOverridableLastProperty) line 149
Mock.SetupRecursive[TSetup](Mock mock, LambdaExpression expression, Func`4 setupLast, Boolean allowNonOverridableLastProperty) line 645
Mock.Setup(Mock mock, LambdaExpression expression, Condition condition) line 500
Mock`1.Setup[TResult](Expression`1 expression) line 452
CampaignValidationServiceTest_L0.ValidateMarketplaceIdsAsync_ShouldLogErrorAndAddToPrimaryError_WhenMainDelegationNotFound() line 63
--- End of stack trace from previous location ---