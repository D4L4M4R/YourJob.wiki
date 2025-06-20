[Fact]
public void GetEntitiesEvolutionExtended_ShouldReturnAllResults()
{
    // Arrange
    using var context = new TestSQLContext(options);
    
    var entity1 = new EvolutionExtendedSQL
    {
        Id = 1,
        Locale = "ES",
        LastUpdateOmega = new DateTime(2024, 01, 10),
        Action = "created"
    };
    
    var entity2 = new EvolutionExtendedSQL
    {
        Id = 2,
        Locale = "ES",
        LastUpdateOmega = new DateTime(2024, 01, 15),
        Action = "updated"
    };

    var excluded = new EvolutionExtendedSQL
    {
        Id = 3,
        Locale = "FR",
        LastUpdateOmega = new DateTime(2024, 01, 05),
        Action = "excluded"
    };

    context.EntitiesEvolutionExtended.AddRange(entity1, entity2, excluded);
    context.SaveChanges();

    var repo = new ViewsRepository(connectionString);

    // Act
    var result = repo.GetViewEntitiesEvolutionExtendedWithContext(context, "ES", new DateTime(2024, 01, 08));

    // Assert
    result.Should().NotBeNull();
    result.Should().HaveCount(2);
    result.Should().OnlyContain(x => x.Locale == "ES" && x.LastUpdateOmega >= new DateTime(2024, 01, 08));
    result.Select(x => x.Action).Should().Contain(new[] { "created", "updated" });
}
