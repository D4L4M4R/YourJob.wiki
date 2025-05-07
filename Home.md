En:
        [Fact]
        public void GetMasterData_WhenThrowsTenantNotConfiguratedException_LogsAndRethrows()
        {
            // Arrange
            var ex = new TenantNotConfiguratedException("tenant error");

            _masterDataService.Setup(x => x.ValidationBetweenTenants(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Throws(ex);

            var orderService = GetOrderServiceMock();

            // Act
            Action act = () => orderService.Object.GetMasterData("origin", "destination");

            // Assert
            act.Should().Throw<TenantNotConfiguratedException>();

            _logService.Verify(x => x.WriteLog(
                "",
                LogCodes.Error,
                It.Is<string>(msg => msg.Contains("TenantNotConfiguratedException")),
                It.IsAny<string>(),
                It.IsAny<string>()), Times.Once);
        }

Me da este error:

Message: 
Moq.MockException : 
Expected invocation on the mock once, but was 0 times: x => x.WriteLog("",  ERROR:999. Error, It.Is<string>(msg => msg.Contains("TenantNotConfiguratedException")), It.IsAny<string>(), It.IsAny<string>())

Performed invocations:

   Mock<IPlasmaLogger:1> (x):

      IPlasmaLogger.WriteLog("",  ERROR:999. Error, "", "Error 'TenantNotConfiguratedException' when getting master data with origin tenanat: origin and destination tennat: destination. ", "{"ClassName":"MasterDataCosmosDBService.Exceptions.TenantNotConfiguratedException","Message":"tenant error","Data":null,"InnerException":null,"HelpURL":null,"StackTraceString":"   at Moq.Behaviors.ThrowException.Execute(Invocation invocation) in /_/src/Moq/Behaviors/ThrowException.cs:line 22\r\n   at Moq.MethodCall.ExecuteCore(Invocation invocation) in /_/src/Moq/MethodCall.cs:line 109\r\n   at Moq.Setup.Execute(Invocation invocation) in /_/src/Moq/Setup.cs:line 84\r\n   at Moq.FindAndExecuteMatchingSetup.Handle(Invocation invocation, Mock mock) in /_/src/Moq/Interception/InterceptionAspects.cs:line 95\r\n   at Moq.Mock.Moq.IInterceptor.Intercept(Invocation invocation) in /_/src/Moq/Interception/Mock.cs:line 17\r\n   at Moq.CastleProxyFactory.Interceptor.Intercept(IInvocation underlying) in /_/src/Moq/Interception/CastleProxyFactory.cs:line 107\r\n   at Castle.DynamicProxy.AbstractInvocation.Proceed()\r\n   at Castle.Proxies.IMasterDataServiceProxy.ValidationBetweenTenants(String tenantOrigin, String tenantDestination, String field)\r\n   at OmegaPartnerAPI.Application.Services.OrderService.GetMasterData(String originTenant, String destinationTenant) in C:\\Projects\\Omega-Partner-API\\OmegaPartnerAPI\\OmegaPartnerAPI.Application\\Services\\OrderService.cs:line 163","RemoteStackTraceString":null,"RemoteStackIndex":0,"ExceptionMethod":null,"HResult":-2146233088,"Source":"Moq","WatsonBuckets":null}")
