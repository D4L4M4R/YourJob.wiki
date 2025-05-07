using Ald.MasterDataServices;
using Ald.Omega.PlasmaLogger.Interfaces;
using AutoMapper;
using CosmosDbServices.Interfaces;
using FluentAssertions;
using FluentValidation;
using Infrastructure;
using MediatR;
using Microsoft.Extensions.Options;
using Moq;
using Omega.Business.Partner.Models.Order;
using OmegaCommunicator;
using OmegaPartnerAPI.Application.Commands;
using OmegaPartnerAPI.Application.Mappers;
using OmegaPartnerAPI.Application.Services;
using OmegaPartnerAPI.Application.Test.Factory;
using RepositoryCosmosDB.CampaignsRepository;
using RepositoryCosmosDB.Models;
using RepositoryCosmosDB.OrdersRepository;
using System.Diagnostics.CodeAnalysis;

namespace OmegaPartnerAPI.Application.Test
{
    [ExcludeFromCodeCoverage]
    public class OrderServiceTest_L0
    {
        private readonly Mock<IPlasmaLogger> mockLogger = new();
        private readonly Mock<IMapper> mockMapper = new();
        private readonly Mock<IOrdersCosmosRepository> mockOrdersRepository = new();
        private readonly Mock<ICampaignCosmosRepository> mockCampaignRepository = new();
        private readonly Mock<IOmegaServiceCommunicator> mockOmegaServiceCommunicator = new();
        private readonly Mock<IMasterDataService> mockMasterDataService = new();
        private readonly Mock<IPartnerService> mockPartnerService = new();
        private readonly Mock<ICommandMapper> mockCommandMapper = new();
        private readonly Mock<IValidator<BookingCreateCommand>> mockValidator = new();
        private readonly Mock<IValidator<OrderCreateCommand>> mockValidatorOrder = new();
        private readonly Mock<IMediator> mockMediator = new();

        private readonly Mock<IOptions<ServiceSettings>> mockServiceSettings = new();
        private readonly Mock<IOptions<PartnerSettings>> mockPartnerSettings = new();

        public OrderServiceTest_L0()
        {
            mockServiceSettings.Setup(x => x.Value).Returns(new ServiceSettings());
            mockPartnerSettings.Setup(x => x.Value).Returns(new PartnerSettings());
        }

        [Fact]
        public async Task CreateOrder_WithValidCommandAndSync_ProcessesOrder()
        {
            // Arrange
            var command = OrderFactory.GetValidOrderCommand("ALDFLEX");

            var campaign = OrderFactory.GetCampaignOrder();

            var partner = new PartnerDocument
            {
                Code = "partner1",
                Tenant = "tenant1"
            };

            var order = OrderFactory.GetOrderDocument();

            mockCampaignRepository.Setup(x => x.GetCampaignById(command.CampaignId, command.MarketplaceId, "ES", command.CountrySource))
                .Returns(campaign);

            mockValidatorOrder.Setup(v => v.Validate(command))
                .Returns(new FluentValidation.Results.ValidationResult());

            mockPartnerService.Setup(p => p.GetPartnerByCode("code")).Returns(partner);

            mockCommandMapper.Setup(m => m.ToOrderCommand(command, "ES")).Returns(order);

            mockOmegaServiceCommunicator
                .Setup(o => o.SendOrderPatchToOmegaAPI(It.IsAny<PartnerOrderModel>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<string>()))
                .Returns(Task.CompletedTask);

            var sut = GetSut();

            // Act
            var result = await sut.CreateOrder(command);

            // Assert
            result.Should().NotBeNull();
        }

        private OrderService GetSut()
        {
            return new OrderService(
                mockServiceSettings.Object,
                mockPartnerSettings.Object,
                mockLogger.Object,
                mockMapper.Object,
                mockOrdersRepository.Object,
                mockCampaignRepository.Object,
                mockOmegaServiceCommunicator.Object,
                mockMasterDataService.Object,
                mockPartnerService.Object,
                mockCommandMapper.Object,
                mockValidator.Object,
                mockValidatorOrder.Object,
                mockMediator.Object
            );
        }
    }
}







---------------------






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
