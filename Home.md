Por qué DeleteParentsWithoutCarsWithContext_WithOneCar_ShouldWork funciona?

	public class CarRepositoryUnitTest_L1
	{
		private readonly Mock<CarRepository> _carRepository;

		public CarRepositoryUnitTest_L1()
		{
			var configuration = TestHelper.GetIConfigurationRoot();

			_carRepository = new Mock<CarRepository>(configuration)
			{
				CallBase = true
			};
		}


		[Fact]
		public async Task DeleteParentsWithoutCarsWithContext_WithOneCar_ShouldWork()
		{
			//ARRANGE
			var connectionStringBuilder = new SqliteConnectionStringBuilder { DataSource = ":memory:" };
			var connection = new SqliteConnection(connectionStringBuilder.ToString());

			var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

			using (var context = new SQLContext(options))
			{
				context.Database.OpenConnection();
				context.Database.EnsureCreated();

				var owner = OwnerFactory.NewOwner(1);
				var campaignParent = ParentFactory.NewParent(1, owner);

				context.Owners.Add(owner);				
				context.CampaignParents.Add(campaignParent);				
				context.Car.Add(CarFactory.NewCar(1, 1, campaignParent));
				context.SaveChanges();

				//ACT
				var result = await _carRepository.Object.DeleteCarsWithoutCampaignGroupWithContext(context);

				//ASSERT
				result.Should().HaveCount(1);
			}
		}
...