[Fact]
public async Task GetEntitiesEvolutionExtended_ShouldReturnAllResults()
{
    // Arrange
    using var context = new TestSQLContext(options);
    var countryDelegation = new CountryDelegationSQL();
    context.EntitiesEvolutionExtended.AddRange(
        new EvolutionSQL(1, countryDelegation, EntityTypeEnum.Campaign, "created", new DateTime(2024, 01, 01), "source1", "notes1", "prev", "new"),
        new EvolutionSQL(2, countryDelegation, EntityTypeEnum.Campaign, "updated", new DateTime(2024, 01, 02), "source2", "notes2", "new", "done")
    );
    await context.SaveChangesAsync();

    var repo = new ViewsRepository(context);

    // Act
    var result = await repo.GetEntitiesEvolutionExtended();

    // Assert
    result.Should().NotBeNull();
    result.Should().HaveCount(2);
    result[0].Action.Should().Be("created");
    result[1].Action.Should().Be("updated");
}
