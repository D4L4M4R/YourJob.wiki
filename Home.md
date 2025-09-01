He convertido la función a public virtual y ese error ya no me da pero cambiando el test así:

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

     cs.Setup(s => s.GetPutPayload(It.IsAny<AutoscoutListing>(), It.IsAny<AutoscoutListing>(), false))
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


Me da este error:

Message: 
Expected sut.Object.Errors to be empty, but found at least one item {
    PartnerCommunicator.Abstractions.Models.Error
    {
        Description = "The mapped value Schwarz of ColorMap is not an integer",
        ErrorType = Type.Warning {value: 0}
    }
}.

  Stack Trace: 
LateBoundTestFramework.Throw(String message)
DefaultAssertionStrategy.HandleFailure(String message)
AssertionScope.AddPreFormattedFailure(String formattedFailureMessage)
AssertionChain.FailWith(Func`1 getFailureReason)
AssertionChain.FailWith(Func`1 getFailureReason)
AssertionChain.FailWith(String message, Object[] args)
GivenSelector`1.FailWith(String message, Object[] args)
<>c__DisplayClass10_0.<BeEmpty>b__0(AssertionChain chain)
AssertionChain.WithExpectation(String message, Action`1 chain, Object[] args)
AssertionChain.WithExpectation(String message, Action`1 chain)
GenericCollectionAssertions`3.BeEmpty(String because, Object[] becauseArgs)
AutoscoutSubmitPricesTest_L0.ReadInformation_WhenMappingOk_AndGetListingOk_ShouldReturnTrueAndBuildRequestObject() line 129
--- End of stack trace from previous location ---

Por qué? lo que quiero es mockear la función GetPutPayload para que me devuelva lo que yo quiero, pero no parece estar cogiéndolo