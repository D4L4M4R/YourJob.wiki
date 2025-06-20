[Fact]
public async Task GetEntityEvolution_ShouldReturnFilteredAndOrderedList()
{
    // ARRANGE
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    var entityType = new EntityTypeEnum(1, "Campaign", "CAMPAIGN");

    using (var context = new TestSQLContext(options))
    {
        context.Database.OpenConnection();
        context.Database.EnsureCreated();

        context.EntitiesEvolutions.AddRange(
            new EvolutionSQL { Id = 1, EntityId = 100, EntityType = entityType },
            new EvolutionSQL { Id = 2, EntityId = 100, EntityType = entityType },
            new EvolutionSQL { Id = 3, EntityId = 200, EntityType = entityType }, // otro entityId
            new EvolutionSQL { Id = 4, EntityId = 100, EntityType = new EntityTypeEnum(2, "Other", "OTHER") } // otro tipo
        );

        context.SaveChanges();
    }

    using (var context = new TestSQLContext(options))
    {
        var repo = new ViewsRepository(TestHelper.GetIConfigurationRoot(options));

        // ACT
        var result = await repo.GetEntityEvolution(100, 1);

        // ASSERT
        result.Should().HaveCount(2);
        result[0].Id.Should().Be(2); // orden descendente
        result[1].Id.Should().Be(1);
    }
}
