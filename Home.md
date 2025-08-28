[Fact]
public async Task GetMakes_DeDE_ForMakeId14_ShouldReturnAtLeastOneMakeAndModel()
{
    // arrange
    var url = "https://listing-creation.api.autoscout24.com/makes?makeId=14&culture=de-DE&marketplace=de";

    // act
    var httpResponse = await _httpClient.GetAsync(url);
    httpResponse.EnsureSuccessStatusCode();

    // aquí viene la magia: dynamic para acceder a .makes
    var dyn = httpResponse.ContentAsType<dynamic>();
    var makesJson = dyn.makes.ToString();

    var makes = System.Text.Json.JsonSerializer.Deserialize<List<Make>>(makesJson,
        new System.Text.Json.JsonSerializerOptions { PropertyNameCaseInsensitive = true });

    // assert
    makes.Should().NotBeNull();
    makes.Should().NotBeEmpty();

    var make14 = makes.FirstOrDefault(m => m.Id == 14);
    make14.Should().NotBeNull();
    make14!.Models.Should().NotBeEmpty();
}
