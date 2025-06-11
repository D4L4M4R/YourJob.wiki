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
			context.Database.OpenConnection();
			context.Database.EnsureCreated();

			context.PlasmaLogs.Add(new PlasmaLogSQL { Id = 1, ActionType = 101 });
			context.SaveChanges();

			var repo = new LogRepository(TestHelper.GetIConfigurationRoot());
			var result = await repo.DeleteLogById(1);

			result.Should().BeTrue();
			context.PlasmaLogs.Count().Should().Be(0);
		}
	}

	[Fact]
	public void GetLogsByActionType_ShouldWork()
	{
		var connectionStringBuilder = new SqliteConnectionStringBuilder { DataSource = ":memory:" };
		var connection = new SqliteConnection(connectionStringBuilder.ToString());
		var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

		using (var context = new SQLContext(options))
		{
			context.Database.OpenConnection();
			context.Database.EnsureCreated();

			context.PlasmaLogs.Add(new PlasmaLogSQL { Id = 1, ActionType = 101, CampaignId = "C1", Environment = "DEV", Date = DateTime.UtcNow });
			context.SaveChanges();

			var repo = new LogRepository(TestHelper.GetIConfigurationRoot());
			var result = repo.GetLogsByActionType(101, "C1", "DEV", null, null, 10, 1);

			result.Results.Should().HaveCount(1);
			result.Results.First().CampaignId.Should().Be("C1");
		}
	}

	[Fact]
	public async Task CreateLog_ShouldWork()
	{
		var connectionStringBuilder = new SqliteConnectionStringBuilder { DataSource = ":memory:" };
		var connection = new SqliteConnection(connectionStringBuilder.ToString());
		var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

		using (var context = new SQLContext(options))
		{
			context.Database.OpenConnection();
			context.Database.EnsureCreated();

			var repo = new LogRepository(TestHelper.GetIConfigurationRoot());
			var result = await repo.CreateLog(new PlasmaLogSQL { Id = 1, ActionType = 101, Date = DateTime.UtcNow });

			result.Should().BeTrue();
			context.PlasmaLogs.Count().Should().Be(1);
		}
	}
}
