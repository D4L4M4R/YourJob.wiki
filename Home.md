[Fact]
public void DrawImage_ShouldReturnImageStream_WhenParametersAreValid()
{
    // Arrange
    var imageWidth = 400;
    var imageHeight = 400;
    var bitmap = new SKBitmap(imageWidth, imageHeight);

    var fields = new Dictionary<FieldNames, string>
    {
        { FieldNames.Title, "Título de prueba" },
        { FieldNames.FinancialInstitution, "Entidad financiera" },
        { FieldNames.TermsInMonths, "36" },
        { FieldNames.YearsKm, "15.000" }
    };

    var values = new Dictionary<FieldNames, string>
    {
        { FieldNames.Title, "Ejemplo de título" },
        { FieldNames.FinancialInstitution, "Banco Ejemplo" },
        { FieldNames.TermsInMonths, "36" },
        { FieldNames.YearsKm, "15000" }
    };

    var pricingPaint = new PricingPaintEvoGermany(
        image: bitmap,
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
    resultStream.Should().NotBeNull();
    resultStream.Length.Should().BeGreaterThan(0);
}
