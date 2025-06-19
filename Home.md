        [Fact]
        public async Task AddMarketplaceDelegation_ShouldAddDelegation()
        {
            // Arrange
            var mkId = "MK123";
            var connection = new SqliteConnection("DataSource=:memory:");
            var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

            using (var context = new SQLContext(options))
            {
                context.Database.OpenConnection();
                context.Database.EnsureCreated();

                var carMarketplace = CarMarketplaceFactory.NewCarMarketplace(1);
                context.CarMarketplaces.Add(carMarketplace);
                context.SaveChanges();
            }

            using (var context = new SQLContext(options))
            {
                var delegationData = new MarketplaceDelegationData("TestDelegation", "https://api.test.com", mkId, "node1,node2", "https://logo.test.com", new List<CarMarketplaceFieldTypeRestrictionData>());

                var carMk = context.CarMarketplaces.FirstOrDefault();

                carMk.Should().NotBeNull();

                // Act
                var result = await _carMarketplaceRepository.Object.AddMarketplaceDelegation(carMk.Id, delegationData);

                // Assert
                result.Should().NotBeNull();
                result.MarketplaceId.Should().Be(mkId);
            }
        }