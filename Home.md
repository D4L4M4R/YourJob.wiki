// Arrange - añadir ítems a ambos objetos
var locale = "es-ES";
var dtoI18NItem = new I18NItemModel { Locale = locale, Description = "Nuevo texto" };
var entityI18NItem = new I18NItem { Locale = locale, Description = "Antiguo texto" };

command.I18NItems = new List<I18NItemModel> { dtoI18NItem };
campaign.I18NItems = new List<I18NItem> { entityI18NItem };

// Necesitas reconstruir el servicio incluyendo el mapper para este test
_mapper.Setup(m => m.Map(dtoI18NItem, entityI18NItem)).Callback<I18NItemModel, I18NItem>((src, dest) =>
{
    dest.Description = src.Description;
});

var cServiceCustom = GetDefaultCampaignService();

// Act
cServiceCustom.Object.UpdateCosmosCampaign(command, campaign);

// Assert adicional
campaign.I18NItems.Single().Description.Should().Be("Nuevo texto");
