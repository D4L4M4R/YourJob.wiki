[Fact]
public void GetImagesByIds_ShouldReturnMatchingImages()
{
    // Arrange
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    var image1 = new ImageSQL { Id = 1, ImageOmegaId = "IMG001" };
    var image2 = new ImageSQL { Id = 2, ImageOmegaId = "IMG002" };
    var image3 = new ImageSQL { Id = 3, ImageOmegaId = "IMG003" };

    using (var context = new TestSQLContext(options))
    {
        context.Database.OpenConnection();
        context.Database.EnsureCreated();
        context.Image.AddRange(image1, image2, image3);
        context.SaveChanges();

        // Act
        var result = _imageRepository.Object.GetImagesByIdsWithContext(context, new List<string> { "IMG001", "IMG003" });

        // Assert
        result.Should().HaveCount(2);
        result.Select(x => x.ImageOmegaId).Should().BeEquivalentTo("IMG001", "IMG003");
    }
}

[Fact]
public void GetImageByOmegaId_ShouldReturnCorrectImage()
{
    // Arrange
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    var image = new ImageSQL { Id = 1, ImageOmegaId = "IMG001" };

    using (var context = new TestSQLContext(options))
    {
        context.Database.OpenConnection();
        context.Database.EnsureCreated();
        context.Image.Add(image);
        context.SaveChanges();

        // Act
        var result = _imageRepository.Object.GetImageByOmegaIdWithContext(context, "IMG001");

        // Assert
        result.Should().NotBeNull();
        result.ImageOmegaId.Should().Be("IMG001");
    }
}

[Fact]
public void DeleteByImageOmegaId_ShouldDeleteImage()
{
    // Arrange
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    var image = new ImageSQL { Id = 1, ImageOmegaId = "IMG001" };

    using (var context = new TestSQLContext(options))
    {
        context.Database.OpenConnection();
        context.Database.EnsureCreated();
        context.Image.Add(image);
        context.SaveChanges();

        // Act
        var result = _imageRepository.Object.DeleteByImageOmegaIdWithContext(context, "IMG001");

        // Assert
        result.Should().BeTrue();
        context.Image.Any(x => x.ImageOmegaId == "IMG001").Should().BeFalse();
    }
}

[Fact]
public void UpdateWithEvolution_ShouldUpdateUrlAndAddEvolution()
{
    // Arrange
    var connection = new SqliteConnection("DataSource=:memory:");
    var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

    var image = new ImageSQL { Id = 1, ImageOmegaId = "IMG001", UrlStorage = "old_url" };
    var updated = new ImageSQL { Id = 1, UrlStorage = "new_url" };

    using (var context = new TestSQLContext(options))
    {
        context.Database.OpenConnection();
        context.Database.EnsureCreated();
        context.Image.Add(image);
        context.SaveChanges();

        // Act
        _imageRepository.Object.UpdateWithEvolutionWithContext(context, updated, "TestSource", "TestNote");

        // Assert
        var modifiedImage = context.Image.First(x => x.Id == 1);
        modifiedImage.UrlStorage.Should().Be("new_url");

        var evolution = context.EntitiesEvolutions.FirstOrDefault(x => x.EntityId == 1);
        evolution.Should().NotBeNull();
        evolution.Source.Should().Be("TestSource");
        evolution.Notes.Should().Be("TestNote");
        evolution.Action.Should().Be("update");
    }
}
