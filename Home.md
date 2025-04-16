Tengo este método al que estoy intentando hacer un test L0:

        public CampaignErroredResultData SolveErroredRequest_WithContext(SQLContext _dbContext, RequestDataReview requestDataReview, RequestErrorTypeEnum errorType, string marketplaceId)
        {
            var cgcd = _dbContext.CampaignGroupCountryDelegation.SingleOrDefault(x => 
                                                                    x.CampaignGroup.Id == requestDataReview.CampaignGroupId &&
                                                                    x.CountryDelegation.Id == requestDataReview.CountryDelegationId);

            if (cgcd is null)
                throw new InvalidOperationException($"Entity CampaignGroupCountryDelegation with CampaignGroupId={requestDataReview.CampaignGroupId} && CountryDelegationId={requestDataReview.CountryDelegationId} not found.");

            var req = _dbContext.Requests.SingleOrDefault(x => x.Id == requestDataReview.RequestId);

            if (req is null)
                throw new InvalidOperationException($"Entity Requests with Id={requestDataReview.RequestId} not found.");

            switch (errorType)
            {
                case RequestErrorTypeEnum.PublishingError:
                    cgcd.CorrectPublishingError();
                    break;

                case RequestErrorTypeEnum.SoldWithError:
                    cgcd.CancelSoldWithError();
                    break;
                case RequestErrorTypeEnum.CancelError:
                default:
                    break;
            }

            req.Open();

            _dbContext.SaveChanges();

            return new CampaignErroredResultData
            {
                Id = requestDataReview?.EntityId,
                MarketplaceId = marketplaceId,
                Result = true,
                Error = string.Empty
            };
        }


Esta es la clase del test:

using Moq;
using RepositorySQLServer.Repositories;
using System.Diagnostics.CodeAnalysis;
using Microsoft.Extensions.Configuration;
using Xunit;
using Ald.Omega.Dispatcher.Domain.Views;
using Ald.Omega.Dispatcher.Domain;
using RepositorySQLServer;
using Ald.Omega.Dispatcher.Domain.Enums;
using FluentAssertions;
using AutoFixture;
using System.Linq;
using Microsoft.EntityFrameworkCore;

namespace RepositorySQLServerTest
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class RequestRepositoryTest_L0
    {
        private readonly IConfiguration _configuration;
        private readonly Mock<RequestRepository> _requestRepository;


        public RequestRepositoryTest_L0()
        {
            _requestRepository = new Mock<RequestRepository>(_configuration)
            {
                CallBase = true
            };
        }

        [Fact]
        public void SolveErroredRequest_WithContext_ShouldSetFieldsCorrectly()
        {
            // Arrange
            var context = new Mock<SQLContext>("FakeConnectionString");
            context.Setup(c => c.SaveChanges()).Returns(1);
            context.Setup(c => c.CampaignGroupCountryDelegation.SingleOrDefault()).Returns(It.IsAny<CampaignGroupCountryDelegationSQL>());
            context.Setup(c => c.Requests.SingleOrDefault()).Returns(It.IsAny<RequestSQL>());

            var mockRequest = new Mock<RequestSQL>();
            mockRequest.Setup(x => x.Open());

            var cgcd = new TestCampaignGroupCountryDelegationSQL();

            var review = new Mock<RequestDataReview>();

            var errorType = RequestErrorTypeEnum.SoldWithError;
            var marketplaceId = "mk";

            // Act
            var result = _requestRepository.Object.SolveErroredRequest_WithContext(
                context.Object, review.Object, errorType, marketplaceId);

            // Assert
            Assert.True(cgcd.CancelCalled);
            mockRequest.Verify(x => x.Open(), Times.Once);
            context.Verify(x => x.SaveChanges(), Times.Once);

            result.Result.Should().BeTrue();
            result.MarketplaceId.Should().Be(marketplaceId);
        }

        class TestCampaignGroupCountryDelegationSQL : CampaignGroupCountryDelegationSQL
        {
            public bool CancelCalled { get; set; }
            public bool CorrectCalled { get; set; }

            public override void CancelSoldWithError()
            {
                CancelCalled = true;
            }

            public override void CorrectPublishingError()
            {
                CorrectCalled = true;
            }
        }
    }
}

Pero con lo que tengo me da este error:

Message: 
System.NotSupportedException : Unsupported expression: ... => ....SingleOrDefault<CampaignGroupCountryDelegationSQL>()
Extension methods (here: Queryable.SingleOrDefault) may not be used in setup / verification expressions.