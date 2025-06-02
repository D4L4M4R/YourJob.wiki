[Fact]
        public async Task GetPartnerTenant_ShouldReturnTenant_WhenResponseIsValid()
        {
            // Arrange
            var expectedTenant = "tenant-value";
            var partner = new { Tenant = expectedTenant };
            var responseMessage = new HttpResponseMessage(HttpStatusCode.OK)
            {
                Content = new StringContent(JsonConvert.SerializeObject(partner), Encoding.UTF8, "application/json")
            };

            var httpClient = MockHttpClient(responseMessage);
            _httpClientFactory.Setup(f => f.CreateClient("OmegaPartnerAPI")).Returns(httpClient);
            var service = new PartnerService(_plasmaLogger.Object, _serviceSettings, _httpClientFactory.Object);

            // Act
            var result = await service.GetPartnerTenant("123");

            // Assert
            Assert.Equal(expectedTenant, result);
        }

        [Fact]
        public async Task GetPartnerTenant_ShouldReturnCode_WhenTenantIsNullOrEmpty()
        {
            // Arrange
            var partner = new { Tenant = string.Empty };
            var responseMessage = new HttpResponseMessage(HttpStatusCode.OK)
            {
                Content = new StringContent(JsonConvert.SerializeObject(partner), Encoding.UTF8, "application/json")
            };

            var httpClient = MockHttpClient(responseMessage);
            _httpClientFactory.Setup(f => f.CreateClient("OmegaPartnerAPI")).Returns(httpClient);
            var service = new PartnerService(_plasmaLogger.Object, _serviceSettings, _httpClientFactory.Object);

            // Act
            var result = await service.GetPartnerTenant("456");

            // Assert
            Assert.Equal("456", result);
        }

        [Fact]
        public async Task GetPartnerTenant_ShouldLogWarningAndReturnNull_WhenResponseIsUnsuccessful()
        {
            // Arrange
            var responseMessage = new HttpResponseMessage(HttpStatusCode.BadRequest);
            var httpClient = MockHttpClient(responseMessage);

            _httpClientFactory.Setup(f => f.CreateClient("OmegaPartnerAPI")).Returns(httpClient);
            var service = new PartnerService(_plasmaLogger.Object, _serviceSettings, _httpClientFactory.Object);

            // Act
            var result = await service.GetPartnerTenant("789");

            // Assert
            Assert.Null(result);
            _plasmaLogger.Verify(p => p.WriteLog("789", LogCodes.Warning, It.Is<string>(s => s.Contains("Partners/789"))), Times.Once);
        }

        private HttpClient MockHttpClient(HttpResponseMessage responseMessage)
        {
            var handler = new Mock<HttpMessageHandler>();
            handler
                .Protected()
                .Setup<Task<HttpResponseMessage>>("SendAsync", ItExpr.IsAny<HttpRequestMessage>(), ItExpr.IsAny<CancellationToken>())
                .ReturnsAsync(responseMessage);

            return new HttpClient(handler.Object);
        }