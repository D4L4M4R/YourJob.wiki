[Fact]
public void DrawImage_ShouldReturnNull_WhenParametersAreInvalid()
{
    // Arrange
    var imageWidth = 400;
    var imageHeight = 400;

    // Imagen con tamaño incorrecto para forzar fallo en ValidateParameters
    var invalidBitmap = new SKBitmap(300, 300); // dimensiones distintas a las esperadas

    var fields = new Dictionary<FieldNames, string>(); // vacío → también fuerza fallo
    var values = new Dictionary<FieldNames, string>(); // vacío

    var pricingPaint = new PricingPaintEvoGermany(
        image: invalidBitmap,
        fields: fields,
        values: values,
        textCurrency: "€",
        textMonths: "meses",
        textColor: "#000000",
        titleColor: "#000000",
        subtitlesColor: "#000000",
        fontType: "Arial",
        textkmYear: "km/año",
        imageWidth: imageWidth,
        imageHeight: imageHeight,
        imageForEfficcienceEnergyTags: null
    );

    // Act
    var resultStream = pricingPaint.DrawImage();

    // Assert
    resultStream.Should().BeNull();
}
