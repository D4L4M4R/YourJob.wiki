[Fact]
public async Task CreateOrder_WithValidCommandAndSync_ProcessesOrder()
{
    // Arrange
    var command = new OrderCreateCommand
    {
        CampaignId = "campaign1",
        MarketplaceId = "mp1",
        CountrySource = "ES"
    };

    var campaign = new CampaignDocument
    {
        MarketplaceId = "mp1",
        CountrySourceParsed = "ES",
        Pricings = new List<object>(),
        SalePrices = new List<object>(),
        LoanPrices = new List<object>()
    };

    var partner = new PartnerDocument
    {
        Code = "partner1",
        Tenant = "tenant1"
    };

    var order = new OrderDocument
    {
        Sync = true
    };

    mockCampaignRepository.Setup(x =>
        x.GetCampaignById(command.CampaignId, command.MarketplaceId, command.CountrySource))
        .Returns(campaign);

    mockValidatorOrder.Setup(v => v.Validate(command))
        .Returns(new FluentValidation.Results.ValidationResult());

    mockPartnerService.Setup(p => p.GetPartnerByCode("mp1")).Returns(partner);

    mockCommandMapper.Setup(m => m.ToOrderCommand(command, "ES")).Returns(order);

    mockOmegaServiceCommunicator
        .Setup(o => o.SendOrderPatchToOmegaAPI(It.IsAny<PartnerOrderModel>(), null, null, false))
        .ReturnsAsync(new PartnerOrderResponseModel());

    var sut = GetSut();

    // Act
    var result = await sut.CreateOrder(command);

    // Assert
    result.Should().NotBeNull();
}


[Fact]
public async Task CreateOrder_WhenCampaignNotFound_ThrowsValidationException()
{
    // Arrange
    var command = new OrderCreateCommand
    {
        CampaignId = "campaign1",
        MarketplaceId = "mp1",
        CountrySource = "ES"
    };

    mockCampaignRepository.Setup(x =>
        x.GetCampaignById(command.CampaignId, command.MarketplaceId, command.CountrySource))
        .Returns((CampaignDocument)null);

    var sut = GetSut();

    // Act
    Func<Task> act = async () => await sut.CreateOrder(command);

    // Assert
    await act.Should().ThrowAsync<OmegaValidationException>()
        .WithMessage("*Campaign not found*");
}

[Fact]
public async Task CreateOrder_WhenFluentValidationFails_ThrowsValidationException()
{
    // Arrange
    var command = new OrderCreateCommand
    {
        CampaignId = "campaign1",
        MarketplaceId = "mp1",
        CountrySource = "ES"
    };

    var campaign = new CampaignDocument
    {
        MarketplaceId = "mp1",
        CountrySourceParsed = "ES"
    };

    var validationResult = new FluentValidation.Results.ValidationResult(
        new List<FluentValidation.Results.ValidationFailure>
        {
            new FluentValidation.Results.ValidationFailure("Field", "Error")
        });

    mockCampaignRepository.Setup(x =>
        x.GetCampaignById(command.CampaignId, command.MarketplaceId, command.CountrySource))
        .Returns(campaign);

    mockValidatorOrder.Setup(v => v.Validate(command)).Returns(validationResult);

    var sut = GetSut();

    // Act
    Func<Task> act = async () => await sut.CreateOrder(command);

    // Assert
    await act.Should().ThrowAsync<OmegaValidationException>()
        .WithMessage("*Wrong information*");
}

[Fact]
public async Task CreateOrder_WhenPartnerNotFound_ThrowsInvalidOperationException()
{
    // Arrange
    var command = new OrderCreateCommand
    {
        CampaignId = "campaign1",
        MarketplaceId = "mp1",
        CountrySource = "ES"
    };

    var campaign = new CampaignDocument
    {
        MarketplaceId = "mp1",
        CountrySourceParsed = "ES"
    };

    mockCampaignRepository.Setup(x =>
        x.GetCampaignById(command.CampaignId, command.MarketplaceId, command.CountrySource))
        .Returns(campaign);

    mockValidatorOrder.Setup(v => v.Validate(command))
        .Returns(new FluentValidation.Results.ValidationResult());

    mockPartnerService.Setup(p => p.GetPartnerByCode("mp1")).Returns((PartnerDocument)null);

    var sut = GetSut();

    // Act
    Func<Task> act = async () => await sut.CreateOrder(command);

    // Assert
    await act.Should().ThrowAsync<InvalidOperationException>()
        .WithMessage("*doesn't exist*");
}

[Fact]
public async Task CreateOrder_WhenCommandMapperReturnsNull_ThrowsArgumentException()
{
    // Arrange
    var command = new OrderCreateCommand
    {
        CampaignId = "campaign1",
        MarketplaceId = "mp1",
        CountrySource = "ES"
    };

    var campaign = new CampaignDocument
    {
        MarketplaceId = "mp1",
        CountrySourceParsed = "ES"
    };

    var partner = new PartnerDocument { Code = "P1", Tenant = "tenant" };

    mockCampaignRepository.Setup(x =>
        x.GetCampaignById(command.CampaignId, command.MarketplaceId, command.CountrySource))
        .Returns(campaign);

    mockValidatorOrder.Setup(v => v.Validate(command))
        .Returns(new FluentValidation.Results.ValidationResult());

    mockPartnerService.Setup(p => p.GetPartnerByCode("mp1")).Returns(partner);

    mockCommandMapper.Setup(m => m.ToOrderCommand(command, "ES"))
        .Returns((OrderDocument)null);

    var sut = GetSut();

    // Act
    Func<Task> act = async () => await sut.CreateOrder(command);

    // Assert
    await act.Should().ThrowAsync<ArgumentException>()
        .WithParameterName("orderCreateCommand");
}


[Fact]
public async Task CreateOrder_WhenSyncIsFalse_CreatesInternallyAndReturnsNull()
{
    // Arrange
    var command = new OrderCreateCommand
    {
        CampaignId = "campaign1",
        MarketplaceId = "mp1",
        CountrySource = "ES"
    };

    var campaign = new CampaignDocument
    {
        MarketplaceId = "mp1",
        CountrySourceParsed = "ES"
    };

    var partner = new PartnerDocument { Code = "P1", Tenant = "tenant" };

    var order = new OrderDocument { Sync = false };

    mockCampaignRepository.Setup(x =>
        x.GetCampaignById(command.CampaignId, command.MarketplaceId, command.CountrySource))
        .Returns(campaign);

    mockValidatorOrder.Setup(v => v.Validate(command))
        .Returns(new FluentValidation.Results.ValidationResult());

    mockPartnerService.Setup(p => p.GetPartnerByCode("mp1")).Returns(partner);

    mockCommandMapper.Setup(m => m.ToOrderCommand(command, "ES")).Returns(order);

    var sut = GetSut();

    // Act
    var result = await sut.CreateOrder(command);

    // Assert
    result.Should().BeNull();
}
