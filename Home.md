por qué este test:

[Fact]
public async Task ReadInformation_WhenMappingOk_AndGetListingOk_ShouldReturnTrueAndBuildRequestObject()
{
    // arrange
    var sellerId = "SELLER_1";
    var listingId = "LIST_99";
    var baseUrl = "https://api.example.com/customers/SELL1/listings";
    var handler = new Mock<HttpMessageHandler>(MockBehavior.Loose);
    var client = CreateHttpClient(handler);

    var settings = new AutoscoutSettings { SellerId = sellerId };
    var sut = new Mock<AutoscoutSubmitPrices>(baseUrl, client, settings, TestHelper.GetMappingDictionary())
    {
        CallBase = true
    };
    sut.Object.SetComponentSettings();

    var campaign = TestHelper.FillCampaign("myCampaign");
    sut.Object._campaign = campaign;

    var remoteListing = new AutoscoutListing { Images = new List<Guid> { Guid.NewGuid() } };
    var cs = new Mock<ICampaignService>(MockBehavior.Strict);

    sut.Setup(p => p.GetAttribute(Constants.ListingId, It.IsAny<IEnumerable<CustomAttribute>>())).Returns(listingId);

    cs.Setup(s => s.GetListing(It.IsAny<HttpClient>(), baseUrl, listingId, It.IsAny<AutoscoutListing>()))
      .ReturnsAsync((remoteListing, []));

    cs.Setup(s => s.GetPutPayload(It.IsAny<AutoscoutListing>(), remoteListing, false))
      .Returns(new AutoscoutListing
      {
          CrossReferenceId = "X",
          Prices = new Prices()
          {
              Dealer = new DealerPrice
              {
                  Price = 12000,
              },
              Public = new PublicPrice
              {
                  Price = 15600
              }
          },
          LeasingOffers = new LeasingOffers()
          {
              Offers = new List<Offer>
            {
                new Offer
                {
                    GrossListPrice = 9000,
                    DownPayment = 7600,
                }
            }
          },
      });

    sut.Object._campaignService = cs.Object;

    var mapperMock = new Mock<AutoscoutMapper>(MockBehavior.Strict);

    mapperMock.Setup(s => s.ToAutoscoutListing(It.IsAny<Campaign>(), It.IsAny<List<Model>>()))
                  .Returns((new AutoscoutListing(), []));

    // act
    var ok = await sut.Object.ReadInformation();

    // assert
    ok.Should().BeTrue();
    sut.Object.Errors.Should().BeEmpty();
}

Me da este error?

Message: 
System.NotSupportedException : Unsupported expression: s => s.ToAutoscoutListing(It.IsAny<Campaign>(), It.IsAny<List<Model>>())
Non-overridable members (here: AutoscoutMapper.ToAutoscoutListing) may not be used in setup / verification expressions.

  Stack Trace: 
Guard.IsOverridable(MethodInfo method, Expression expression) line 99
MethodExpectation.ctor(LambdaExpression expression, MethodInfo method, IReadOnlyList`1 arguments, Boolean exactGenericTypeArguments, Boolean skipMatcherInitialization, Boolean allowNonOverridable) line 87
ExpressionExtensions.<Split>g__Split|5_0(Expression e, Expression& r, MethodExpectation& p, Boolean assignment, Boolean allowNonOverridableLastProperty) line 219
ExpressionExtensions.Split(LambdaExpression expression, Boolean allowNonOverridableLastProperty) line 149
Mock.SetupRecursive[TSetup](Mock mock, LambdaExpression expression, Func`4 setupLast, Boolean allowNonOverridableLastProperty) line 645
Mock.Setup(Mock mock, LambdaExpression expression, Condition condition) line 500
Mock`1.Setup[TResult](Expression`1 expression) line 452
AutoscoutSubmitPricesTest_L0.ReadInformation_WhenMappingOk_AndGetListingOk_ShouldReturnTrueAndBuildRequestObject() line 121
--- End of stack trace from previous location ---
