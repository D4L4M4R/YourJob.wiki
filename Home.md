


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
            var request = new Mock<RequestSQL>();
            var cgcd = new Mock<CampaignGroupCountryDelegationSQL>();

            RequestErrorTypeEnum errorType = RequestErrorTypeEnum.SoldWithError;

            var context = new Mock<SQLContext>();

            // Act
            var result = _requestRepository.Object.SolveErroredRequest_WithContext(context.Object, It.IsAny<RequestDataReview>(), errorType, "mk");

            // Assert
            cgcd.Verify(x => x.CancelSoldWithError(), Times.Once);
            request.Verify(x => x.Open(), Times.Once);
            context.Verify(x => x.SaveChanges(), Times.Once);

            Assert.True(result.Result);
            Assert.Equal("mk", result.MarketplaceId);
            Assert.Equal(request.Object.EntityId, result.Id);
        }



RepositorySQLServerTest.RequestRepositoryTest_L0.SolveErroredRequest_WithContext_ShouldSetFieldsCorrectly
  Source: RequestRepositoryTest_L0.cs line 41
  Duration: 63 ms

 Message: 
   System.ArgumentException : Can not instantiate proxy of class: RepositorySQLServer.SQLContext.
   Could not find a parameterless constructor. (Parameter 'constructorArguments')
   ---- System.MissingMethodException : Constructor on type 'Castle.Proxies.SQLContextProxy' not found.

 Stack Trace: 
   ProxyGenerator.CreateClassProxyInstance(Type proxyType, List`1 proxyArguments, Type classToProxy, Object[] constructorArguments)
   ProxyGenerator.CreateClassProxy(Type classToProxy, Type[] additionalInterfacesToProxy, ProxyGenerationOptions options, Object[] constructorArguments, IInterceptor[] interceptors)
   CastleProxyFactory.CreateProxy(Type mockType, IInterceptor interceptor, Type[] interfaces, Object[] arguments) line 62
   Mock`1.InitializeInstance() line 309
   Mock`1.OnGetObject() line 323
   Mock.get_Object() line 181
   Mock`1.get_Object() line 281
   RequestRepositoryTest_L0.SolveErroredRequest_WithContext_ShouldSetFieldsCorrectly() line 52
   RuntimeMethodHandle.InvokeMethod(Object target, Void** arguments, Signature sig, Boolean isConstructor)
   MethodBaseInvoker.InvokeWithNoArgs(Object obj, BindingFlags invokeAttr)
   ----- Inner Stack Trace -----
   RuntimeType.CreateInstanceImpl(BindingFlags bindingAttr, Binder binder, Object[] args, CultureInfo culture)
   ProxyGenerator.CreateClassProxyInstance(Type proxyType, List`1 proxyArguments, Type classToProxy, Object[] constructorArguments)



------------------------------------------


[Fact]
public async Task GetErroredRequests_WithContext_ShouldReturnFilteredRequests()
{
    // Arrange
    var fakeRequests = new List<RequestSQL>
    {
        new RequestSQL
        {
            Id = 1,
            EntityId = "101",
            CountryDelegation = new CountryDelegationSQL
            {
                Id = 1,
                MarketplaceDelegation = new MarketplaceDelegationSQL { MarketplaceId = "mp1" }
            },
            RequestType = RequestTypeEnum.SubmitCampaign,
            EntityType = EntityTypeEnum.Campaign,
            Date = DateTime.Now
        }
    }.AsQueryable();

    var mockRequestDbSet = new Mock<DbSet<RequestSQL>>();
    mockRequestDbSet.As<IQueryable<RequestSQL>>().Setup(m => m.Provider).Returns(fakeRequests.Provider);
    mockRequestDbSet.As<IQueryable<RequestSQL>>().Setup(m => m.Expression).Returns(fakeRequests.Expression);
    mockRequestDbSet.As<IQueryable<RequestSQL>>().Setup(m => m.ElementType).Returns(fakeRequests.ElementType);
    mockRequestDbSet.As<IQueryable<RequestSQL>>().Setup(m => m.GetEnumerator()).Returns(fakeRequests.GetEnumerator());

    var context = new Mock<SQLContext>("fake");
    context.Setup(c => c.Requests).Returns(mockRequestDbSet.Object);

    var repo = new RequestRepository(Mock.Of<IConfiguration>());

    var input = new ErroredRequestsData
    {
        MarketplaceId = "mp1",
        CampaignsId = new List<int> { 101 },
        ErrorType = RequestErrorTypeEnum.PublishingError,
        CountryCode = "ES"
    };

    // Act
    var result = await repo.GetErroredRequests_WithContext(context.Object, input);

    // Assert
    // Aquí puedes verificar resultado o mocks
}

