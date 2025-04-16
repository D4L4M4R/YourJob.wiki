        [Fact]
        public void SolveErroredRequest_WithContext_ShouldSetFieldsCorrectly()
        {
            // Arrange
            var mockRequest = new Mock<RequestSQL>();
            mockRequest.Setup(x => x.Open());
            mockRequest.SetupGet(x => x.Id).Returns(1);

            var cgcd = new Mock<CampaignGroupCountryDelegationSQL>();

            var review = new RequestDataReview
            {
                CampaignGroupId = 100,
                CountryDelegationId = 200,
                RequestId = 1,
                EntityId = "123"
            };

            var context = new Mock<SQLContext>("FakeConnectionString");
            context.Setup(c => c.CampaignGroupCountryDelegation).Returns(It.IsAny<DbSet<CampaignGroupCountryDelegationSQL>>());
            context.Setup(c => c.Requests).Returns(It.IsAny<DbSet<RequestSQL>>());
            context.Setup(c => c.SaveChanges()).Returns(1);

            var marketplaceId = "mk";

            // Act
            var result = _requestRepository.Object.SolveErroredRequest_WithContext(
                context.Object, review, RequestErrorTypeEnum.SoldWithError, marketplaceId);

            // Assert
            mockRequest.Verify(x => x.Open(), Times.Once);
            context.Verify(x => x.SaveChanges(), Times.Once);
            result.Result.Should().BeTrue();
            result.MarketplaceId.Should().Be(marketplaceId);
            result.Id.Should().Be("123");
        }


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

    public class RequestDataReview
    {
        public int CampaignGroupId { get; set; }
        public int CountryDelegationId { get; set; }
        public int RequestId { get; set; }
        public string PublicationStatus { get; set; }
        public RequestTypeEnum RequestType { get; set; }
        public bool SoldWithError { get; set; }
        public string EntityId { get; set; }
        public string MarketplaceId { get; set; }
        public DateTime Date { get; set; }
    }


Message: 
  System.NotSupportedException : Unsupported expression: x => x.Id
  Non-overridable members (here: BaseEntitySQL.get_Id) may not be used in setup / verification expressions.