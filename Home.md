public class LogRepositoryTest_L1
{
	private readonly Mock<LogRepository> _logRepository;

	public LogRepositoryTest_L1()
	{
		var configuration = TestHelper.GetIConfigurationRoot();

		_logRepository = new Mock<LogRepository>(configuration)
		{
			CallBase = true
		};
	}

	[Fact]
	public void GetLogs_ShouldWork()
	{
		var connectionStringBuilder = new SqliteConnectionStringBuilder { DataSource = ":memory:" };
		var connection = new SqliteConnection(connectionStringBuilder.ToString());
		var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

		using (var context = new SQLContext(options))
		{
			context.Database.OpenConnection();
			context.Database.EnsureCreated();

			// Seed logs
			context.PlasmaLogs.Add(new PlasmaLogSQL { Id = 1, ActionType = 999, Date = DateTime.Now });
			context.PlasmaLogs.Add(new PlasmaLogSQL { Id = 2, ActionType = 900, Date = DateTime.Now }); // Excluded
			context.SaveChanges();

			var repo = new LogRepository(TestHelper.GetIConfigurationRoot());
			var logs = repo.GetLogs();

			logs.Should().HaveCount(1);
			logs.First().Id.Should().Be(1);
		}
	}

	[Fact]
	public void GetErrors_ShouldWork()
	{
		var connectionStringBuilder = new SqliteConnectionStringBuilder { DataSource = ":memory:" };
		var connection = new SqliteConnection(connectionStringBuilder.ToString());
		var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

		using (var context = new SQLContext(options))
		{
			context.Database.OpenConnection();
			context.Database.EnsureCreated();

			context.PlasmaLogs.Add(new PlasmaLogSQL { Id = 1, ActionType = 101, Environment = "DEV", Date = DateTime.UtcNow.AddDays(-1) });
			context.PlasmaLogs.Add(new PlasmaLogSQL { Id = 2, ActionType = 102, Environment = "DEV", Date = DateTime.UtcNow.AddDays(-5) });
			context.SaveChanges();

			var repo = new LogRepository(TestHelper.GetIConfigurationRoot());
			var result = repo.GetErrors(new List<int> { 101, 102 }, "DEV", null, null, 10, 1);

			result.Results.Should().HaveCount(2);
		}
	}

	[Fact]
	public async Task DeleteLogById_ShouldWork()
	{
		var connectionStringBuilder = new SqliteConnectionStringBuilder { DataSource = ":memory:" };
		var connection = new SqliteConnection(connectionStringBuilder.ToString());
		var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

		using (var context = new SQLContext(options))
		{
			context.Database.Op
