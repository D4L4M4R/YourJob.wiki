[Fact]
public async Task GetEntityEvolution_ShouldReturnFilteredOrderedResults()
{
    // ARRANGE
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    using (var context = new TestSQLContext(options))
    {
        context.Database.OpenConnection();
        context.Database.EnsureCreated();

        // Preparamos un EntityTypeEnum persistido
        var entityType = new EntityTypeEnum("CampaignGroup", 6); // Código que usaremos en el filtro
        context.Add(entityType);

        // País simulado (obligatorio para el constructor EvolutionSQL)
        var owner = OwnerFactory.NewOwner(1);
        var marketplace = new MarketplaceDelegationSQL("M1", "https://api", "MKT1", "-", "nodes");
        var countryDelegation = new CountryDelegationSQL(owner, marketplace);

        context.AddRange(owner, marketplace, countryDelegation);

        // Evoluciones: 2 coinciden con filtro (EntityId=10 y EntityType=6), 1 no
        var evo1 = new EvolutionSQL(10, countryDelegation, entityType, "CREATED", DateTime.UtcNow.AddDays(-2), "SRC", "NOTE", "Old", "New");
        var evo2 = new EvolutionSQL(10, countryDelegation, entityType, "UPDATED", DateTime.UtcNow.AddDays(-1), "SRC", "NOTE", "Old2", "New2");
        var evo3 = new EvolutionSQL(99, countryDelegation, entityType, "IGNORED", DateTime.UtcNow, "SRC", "NOTE", "X", "Y");

        context.EntitiesEvolutions.AddRange(evo1, evo2, evo3);
        context.SaveChanges();
    }

    using (var context = new TestSQLContext(options))
    {
        var repo = new ViewsRepository(TestHelper.GetIConfigurationRoot(options));

        // ACT
        var result = await repo.GetEntityEvolution(10, 6);

        // ASSERT
        result.Should().HaveCount(2);
        result[0].Action.Should().Be("UPDATED"); // Orden descendente por Id
        result[1].Action.Should().Be("CREATED");
        result.All(e => e.EntityId == 10).Should().BeTrue();
        result.All(e => e.EntityType.Code == 6).Should().BeTrue();
    }
}
