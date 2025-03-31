Estoy creando este test:

        [Fact]
        public async Task CampaignsController_withCorrectData_ShouldBeOk()
        {
            //Arrange
            var id = 1;
            var mkId = 8;
            var path = $"CarMarketplace/{id}/MarketplaceDelegations/{mkId}";

            var client = _factory.WithWebHostBuilder(builder =>
            {
                builder.ConfigureTestServices(services =>
                {
                    services.AddScoped<IMarketplaceDelegationRepository, MarketplaceDelegationRepository>();
                    services.AddScoped<IPlasmaLogger, PlasmaLogger>();
                    services.AddScoped<ICarMarketplaceRepository, CarMarketplaceRepository>();
                    services.AddScoped<IMarketplaceDelegationService, MarketplaceDelegationService>();
                    services.AddScoped<IValidator<MarketplaceDelegationUpdateCommand>>();
                    services.AddScoped<IValidator<MarketplaceDelegationCreationCommand>>();
                    services.AddScoped<IMapper>();
                });
            })
            .CreateClient();

            //Act
            var response = await DoCall(HttpMethod.Get, path, new List<HttpStatusCode>() { HttpStatusCode.OK }, client);

            //Assert                        

            var responseString = await response.Content.ReadAsStringAsync();
            var result = JsonConvert.DeserializeObject<MarketplaceDelegationDetail>(responseString);

            result.Should().NotBeNull();
            response.StatusCode.Should().Be(HttpStatusCode.OK);

        }


Y al ejecutarlo me da este error:

Message: 
  System.ArgumentException : Cannot instantiate implementation type 'FluentValidation.IValidator`1[Ald.Omega.Dispatcher.Application.MarketplaceDelegations.MarketplaceDelegationUpdateCommand]' for service type 'FluentValidation.IValidator`1[Ald.Omega.Dispatcher.Application.MarketplaceDelegations.MarketplaceDelegationUpdateCommand]'.
