Vamos a hacer un alto porque creo que ya hay tests que cubren parte así que sería ver qué no está cubierto para SonarQube y cubrir las partes que falten. Esta es la clase:

using Ald.MasterDataServices;
using Ald.Omega.PlasmaLogger.Interfaces;
using AutoMapper;
using CosmosDbServices.Interfaces;
using FluentValidation;
using Infrastructure;
using MasterDataCosmosDBService.Exceptions;
using MediatR;
using Microsoft.Extensions.Options;
using Omega.Business.Base.Enums;
using Omega.Business.Filters;
using Omega.Business.Partner.Models.Order;
using Omega.Business.Validation;
using OmegaCommunicator;
using OmegaPartnerAPI.Application.Commands;
using OmegaPartnerAPI.Application.CommandValidation;
using OmegaPartnerAPI.Application.Mappers;
using RepositoryCosmosDB.CampaignsRepository;
using RepositoryCosmosDB.Exceptions;
using RepositoryCosmosDB.Models;
using RepositoryCosmosDB.OrdersRepository;
using System;
using System.Collections.Generic;
using System.Runtime.CompilerServices;
using System.Threading.Tasks;
using CampaignDocument = RepositoryCosmosDB.Models.CampaignDocument;

[assembly: InternalsVisibleTo("OmegaPartnerAPI.IntegrationsTests"),
		   InternalsVisibleTo("OmegaPartnerAPI_Services.Test"),
           InternalsVisibleTo("OmegaPartnerAPI.Application.Test")]
namespace OmegaPartnerAPI.Application.Services
{

	/// <summary>
	/// Order operations
	/// </summary>
	public class OrderService : OrderServiceBase, IOrderService
	{
		private readonly ICommandMapper _commandMapper;
		private readonly IValidator<BookingCreateCommand> _validator;
		private readonly IValidator<OrderCreateCommand> _validatorOrder;
		private readonly IMediator _mediator;

		/// <summary>
		/// Constructor
		/// </summary>
		/// <param name="serviceSettings"></param>
		/// <param name="partnerSettings"></param>
		/// <param name="logService"></param>
		/// <param name="mapper"></param>
		/// <param name="ordersRepository"></param>
		/// <param name="campaignCosmosRepository"></param>
		/// <param name="omegaServiceCommunicator"></param>
		/// <param name="mappingDictionarySettings"></param>
		/// <param name="partnerService"></param>
		public OrderService(IOptions<ServiceSettings> serviceSettings, IOptions<PartnerSettings> partnerSettings, IPlasmaLogger logService, IMapper mapper, IOrdersCosmosRepository ordersRepository, ICampaignCosmosRepository campaignCosmosRepository, IOmegaServiceCommunicator omegaServiceCommunicator, IMasterDataService masterDataService, IPartnerService partnerService, ICommandMapper commandMapper, IValidator<BookingCreateCommand> validator, IValidator<OrderCreateCommand> validatorOrder, IMediator mediator) : base(serviceSettings, partnerSettings, logService, mapper, ordersRepository, campaignCosmosRepository, omegaServiceCommunicator, partnerService, masterDataService)
		{
			_commandMapper = commandMapper;
			_validator = validator;
			_validatorOrder = validatorOrder;
			_mediator = mediator;
		}
		/// <summary>
		/// Validate, create and store a new order in Cosmos
		/// </summary>
		/// <param name="orderCreateCommand"></param>       
		/// <exception cref="OmegaValidationException">When the required parameters are empty or the command validation failed</exception>
		public async Task<PartnerOrderResponseModel> CreateOrder(OrderCreateCommand orderCreateCommand)
		{
			CampaignDocument campaign;
			try
			{
				campaign = _campaignCosmosRepository.GetCampaignById(orderCreateCommand.CampaignId, orderCreateCommand.MarketplaceId, countrySource: orderCreateCommand.CountrySource);
			}
			catch (Exception ex)
			{
				_logService.WriteLog("OrderService", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error getting related campaign for the order {orderCreateCommand.CampaignId}/{orderCreateCommand.MarketplaceId}/{orderCreateCommand.CountrySource}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
			if (campaign == null)
			{
				throw new OmegaValidationException("Wrong campaign", nameof(campaign), "Campaign not found");
			}

			orderCreateCommand.SetCampaignMarketplaceId(campaign.MarketplaceId);
			if (string.IsNullOrWhiteSpace(orderCreateCommand.MarketplaceId))
			{
				orderCreateCommand.SetCampaignMarketplaceId(campaign.MarketplaceId);
			}
			if (string.IsNullOrWhiteSpace(orderCreateCommand.CountrySource))
			{
				orderCreateCommand.SetCountrySource(campaign.CountrySourceParsed);
			}
			orderCreateCommand.SetCampaignPricing(new OrderCreateCommand.PricingCampaignCommand(campaign.Pricings, campaign.SalePrices, campaign.LoanPrices));

			//Validate with the fluentValidator
			var validationResult = _validatorOrder.Validate(orderCreateCommand);
			if (!validationResult.IsValid)
			{
				throw new OmegaValidationException("Wrong information when the order is being tried to be created", validationResult.Errors);
			}

			await ValidateValidValues(orderCreateCommand, campaign.CountrySourceParsed);

			PartnerDocument partner;
			try
			{
				partner = _partnerService.GetPartnerByCode(orderCreateCommand.MarketplaceId);
			}
			catch (Exception ex)
			{
				_logService.WriteLog("OrderService", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error getting partner by marketplace id {orderCreateCommand.MarketplaceId}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
			if (partner == null)
			{
				throw new InvalidOperationException($"Partner {orderCreateCommand.MarketplaceId} doesn't exist");
			}

			OrderDocument orderCosmos = _commandMapper.ToOrderCommand(orderCreateCommand, campaign.CountrySource);
			if (orderCosmos == null)
			{
				throw new ArgumentException($"The command couldn't be mapped", nameof(orderCreateCommand));
			}
			//If partner is sync, store the order and finish because Omega will pull the order later
			if (!orderCosmos.Sync ?? false)
			{
				//To obtain it decrypt
				CreateOrderInternally(orderCosmos);
				return null;
			}
			//With the response we update the final stock
			else
			{
				return await ProcessOrderPartnerAsync(orderCosmos, campaign, partner.Tenant ?? partner.Code, useMapping: true);
			}
		}

		protected virtual internal async Task ValidateValidValues(OrderCreateCommand orderCreateCommand, string countrySourceParsed)
		{
			var data = GetMasterData(originTenant: orderCreateCommand.MarketplaceId, destinationTenant: countrySourceParsed);
			ValidateValue validateValues = new ValidateValue(data);
			//Validate with the validValues Validator
			var orderCreateValidationCommand = new OrderCreateValidationCommand(orderCreateCommand, validateValues);
			var validValuesValidationResult = await _mediator.Send(orderCreateValidationCommand);
			if (validValuesValidationResult?.Count > 0)
			{
				throw new OmegaValidationException("Wrong information when the order is being tried to be created - valid values", validValuesValidationResult);
			}
		}
		/// <summary>
		/// Get MasterData
		/// </summary>
		/// <param name="originTenant"></param>
		/// <param name="destinationTenant"></param>
		/// <returns></returns>
		protected internal virtual MappingDictionary GetMasterData(string originTenant, string destinationTenant)
		{
			if (string.IsNullOrWhiteSpace(originTenant))
			{
				throw new ArgumentException("Wrong data parameter", nameof(originTenant));
			}
			try
			{
				return _masterDataService.ValidationBetweenTenants(originTenant, destinationTenant);
			}
			catch (TenantNotConfiguratedException ex)
			{
				_logService.WriteLog("", LogCodes.Error, errorDescription: $"Error 'TenantNotConfiguratedException' when getting master data with origin tenanat: {originTenant} and destination tennat: {destinationTenant}. ", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
			catch (Exception ex)
			{
				_logService.WriteLog("", LogCodes.Error, errorDescription: $"Error getting master data with origin tenanat: {originTenant} and destination tennat: {destinationTenant}. ", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
		}
		/// <summary>
		/// Validate, create and store a new order in Cosmos
		/// </summary>
		/// <param name="bookingCreateCommand"></param>       
		public async Task<PartnerOrderResponseModel> CreateOrder(BookingCreateCommand bookingCreateCommand)
		{
			CampaignDocument campaign;
			try
			{
				campaign = _campaignCosmosRepository.GetCampaignById(bookingCreateCommand.CampaignId, bookingCreateCommand.MarketplaceId, countrySource: bookingCreateCommand.CountrySource);
			}
			catch (Exception ex)
			{
				_logService.WriteLog("OrderService", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error getting related campaign for the order {bookingCreateCommand.CampaignId}/{bookingCreateCommand.MarketplaceId}/{bookingCreateCommand.CountrySource}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
			if (campaign == null)
			{
				throw new OmegaValidationException("Wrong campaign", nameof(campaign), "Campaign not found");
			}
			bookingCreateCommand.SetCampaignMarketplaceId(campaign.MarketplaceId);
			//Validate with the fluentValidator
			var validationResult = _validator.Validate(bookingCreateCommand);
			if (!validationResult.IsValid)
			{
				throw new OmegaValidationException("Wrong information when the order is being tried to be created", validationResult.Errors);
			}

			PartnerDocument partner;
			try
			{
				partner = _partnerService.GetPartnerByCode(bookingCreateCommand.MarketplaceId);
			}
			catch (Exception ex)
			{
				_logService.WriteLog("OrderService", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error getting partner by marketplace id {bookingCreateCommand.MarketplaceId}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
			if (partner == null)
			{
				throw new InvalidOperationException($"Partner {bookingCreateCommand.MarketplaceId} doesn't exist");
			}

			OrderDocument orderCosmos = _commandMapper.ToBookingCommand(bookingCreateCommand, new PartnerCommandInfo(partner.IsSync, _partnerSettings.CountryURLBase, partner.CountryURL)) ?? throw new ArgumentException($"The command couldn't be mapped", nameof(bookingCreateCommand));
			//If partner is sync, store the order and finish because Omega will pull the order later
			if (!orderCosmos.Sync ?? false)
			{
				//To obtain it decrypt
				CreateOrderInternally(orderCosmos);
				return null;
			}
			//With the response we update the final stock
			else
			{
				return await ProcessOrderPartnerAsync(orderCosmos, campaign, partner.Tenant ?? partner.Code, useMapping: true);
			}
		}
		/// <summary>
		/// Get order by order marketplaceId and marketplaceId
		/// </summary>
		/// <param name="marketplaceOrderId"></param>
		/// <param name="marketplaceId"></param>
		/// <returns></returns>
		public OrderDocument GetOrderByIdMarketplaceId(string marketplaceOrderId, string marketplaceId)
		{
			try
			{
				return _ordersRepository.GetOrderByOrderMarketplaceId(marketplaceOrderId, marketplaceId);
			}
			catch (Exception ex)
			{
				_logService.WriteLog("OrderService", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error getting order by order marketplace id {marketplaceOrderId} and marketplaceId {marketplaceId}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
		}

		/// <summary>
		/// Get order by id
		/// </summary>
		/// <param name="omegaId"></param>
		/// <param name="id"></param>
		/// <param name="countrySource"></param>
		/// <returns></returns>
		public OrderDocument GetOrderById(bool omegaId, string id, string countrySource)
		{
			try
			{
				if (omegaId)
				{
					return _ordersRepository.GetOrderByInternalIdCountrySource(id, countrySource);
				}
				else
				{
					return _ordersRepository.GetOrderByPartnerIdCountrySource(id, countrySource);
				}
			}
			catch (Exception ex)
			{
				_logService.WriteLog("GetOrderById", LogCodes.Error, errorDescription: $"Error GetOrderById OmegaID:{omegaId} - id {id} CS {countrySource}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
		}
		/// <summary>
		/// Get Order By InternalId CountrySource
		/// </summary>
		/// <param name="operationId"></param>
		/// <param name="countrySource"></param>
		/// <returns></returns>
		public OrderDocument GetOrderByInternalIdCountrySource(string operationId, string countrySource)
		{
			try
			{
				return _ordersRepository.GetOrderByInternalIdCountrySource(operationId, countrySource);
			}
			catch (Exception ex)
			{
				_logService.WriteLog("OrderService", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error getting order by internal id {operationId} and countrySource {countrySource}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
		}
		/// <summary>
		/// Get orders by last update
		/// </summary>
		/// <param name="aux"></param>
		/// <param name="countrySource"></param>
		/// <returns></returns>
		public List<OrderDocument> GetOrdersByLastUpdate(DateTime aux, string countrySource)
		{
			try
			{
				return _ordersRepository.GetOrdersByLastUpdate(aux, countrySource);
			}
			catch (Exception ex)
			{
				_logService.WriteLog("OrderService", Omega.Business.Base.Enums.LogCodes.Error, errorDescription: $"Error getting order by date {aux} and countrySource {countrySource}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
		}

		/// <summary>
		/// Change order marketplace id
		/// </summary>
		/// <param name="omegaId"></param>
		/// <param name="mkId"></param>
		/// <returns></returns>
		public async Task ChangeMarketplaceId(string omegaId, string mkId)
		{
			try
			{
				await _ordersRepository.UpdateOrderMarketplaceId(omegaId, mkId);
			}
			catch (OrderNotFoundException ex)
			{
				_logService.WriteLog("", Omega.Business.Base.Enums.LogCodes.Error, string.Empty, $"Order not found when updating CosmosDB order {omegaId} with marketplace id {mkId}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
			catch (ExistingMarketplaceOrderIdException ex)
			{
				_logService.WriteLog("", Omega.Business.Base.Enums.LogCodes.Error, string.Empty, $"Marketplace order id already exists when updating CosmosDB order {omegaId} with marketplace id {mkId}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
			catch (Exception ex)
			{
				_logService.WriteLog("", Omega.Business.Base.Enums.LogCodes.Error, string.Empty, $"Error updating CosmosDB order {omegaId} with marketplace id {mkId}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}
		}
	}
}


Y estos los tests que ya existían:

using Ald.MasterDataServices;
using Ald.Omega.PlasmaLogger.Interfaces;
using AutoMapper;
using CosmosDbServices.Interfaces;
using FluentAssertions;
using FluentValidation;
using FluentValidation.Results;
using Infrastructure;
using MediatR;
using Microsoft.Azure.Cosmos;
using Microsoft.Extensions.Options;
using Moq;
using Omega.Business.Partner.Models.Order;
using Omega.Business.Validation;
using OmegaCommunicator;
using OmegaPartnerAPI.Application.Commands;
using OmegaPartnerAPI.Application.Mappers;
using OmegaPartnerAPI.Application.Services;
using OmegaPartnerAPI.IntegrationsTests.Factory;
using RepositoryCosmosDB.CampaignsRepository;
using RepositoryCosmosDB.Models;
using RepositoryCosmosDB.OrdersRepository;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Net;
using System.Threading.Tasks;
using Xunit;

namespace OmegaPartnerAPI.IntegrationsTests.Services
{
	[Trait("Level", "L0")]
	[ExcludeFromCodeCoverage]
	public class OrderServiceTests_L0
	{
		private readonly Mock<IOptions<ServiceSettings>> _serviceSettings;
		protected readonly IOptions<PartnerSettings> _partnerSettings = null;

		private readonly Mock<IPlasmaLogger> _logService;
		private readonly Mock<IMapper> _mapper;
		private readonly Mock<IOrdersCosmosRepository> _ordersRepository;
		private readonly Mock<ICampaignCosmosRepository> _campaignCosmosRepository;
		private readonly Mock<IOmegaServiceCommunicator> _omegaServiceCommunicator;
		private readonly Mock<IMasterDataService> _masterDataService;
		private readonly Mock<IPartnerService> _partnerService;
		private readonly Mock<ICommandMapper> _commandMapper;
		private readonly Mock<IValidator<BookingCreateCommand>> _validator;
		private readonly Mock<IValidator<OrderCreateCommand>> _validatorOrder;
		private readonly Mock<IMediator> _mediator;
		private readonly MappingDictionary _mappingDictionary = null;
		private readonly OrderCreateCommand _orderCreateCommand = null;
		private readonly BookingCreateCommand _bookingCreateCommand = null;

		public OrderServiceTests_L0()
		{
			_serviceSettings = new Mock<IOptions<ServiceSettings>>();
			_partnerSettings = Options.Create<PartnerSettings>(GetServiceSettings());

			_logService = new Mock<IPlasmaLogger>();
			_mapper = new Mock<IMapper>();
			_ordersRepository = new Mock<IOrdersCosmosRepository>();
			_campaignCosmosRepository = new Mock<ICampaignCosmosRepository>();
			_omegaServiceCommunicator = new Mock<IOmegaServiceCommunicator>();
			_masterDataService = new Mock<IMasterDataService>();
			_partnerService = new Mock<IPartnerService>();
			_commandMapper = new Mock<ICommandMapper>();
			_validator = new Mock<IValidator<BookingCreateCommand>>();
			_validatorOrder = new Mock<IValidator<OrderCreateCommand>>();
			_mediator = new Mock<IMediator>();

			_orderCreateCommand = OrderFactory.GetValidOrderCommand("ALDFLEX");
			_mappingDictionary = new MappingDictionary("sourceTenant", "destinationTenant", new List<MappingDictionary.MappingValue>()) { };
			_bookingCreateCommand = OrderFactory.GetValidBookingCommand("ALDFLEX");
		}

		public static PartnerSettings GetServiceSettings()
		{
			return new PartnerSettings()
			{
				ChangeOrderStatus = "SetEstadoContrato",
				ChangeOrderStatusReal = "SetEstadoContrato",
				CloseOperation = "SetEstadoContrato",
				CloseOperationReal = "SetEstadoContrato",
				CountryURLBase = "-",
				PartnerURLBase = "http://localhost/MockAmazon/api/Partners/",
				PartnerURLRealBase = "-",
				Real = false
			};
		}

		private Mock<OrderService> CreateDefaultServices(bool booking = false, bool getCampaignById = false, bool validateOrder = false, bool getPartnerByCode = false, bool toOrderCommand = false, bool checkIfOrderExists = false, bool createOrderInternally = false, bool addAsync = false)
		{
			_logService.Setup(x => x.WriteLog(It.IsAny<string>(), It.IsAny<Omega.Business.Base.Enums.LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns(true).Verifiable("Log Not executed");

			if (!getCampaignById)
			{
				_campaignCosmosRepository.Setup(x => x.GetCampaignById(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns(OrderFactory.GetCampaignOrder());
			}
			else
			{
				_campaignCosmosRepository.Setup(x => x.GetCampaignById(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Throws(new Exception());
			}
			if (!validateOrder)
			{
				if (!booking)
				{
					_validatorOrder.Setup(x => x.Validate(It.IsAny<OrderCreateCommand>())).Returns(new ValidationResult());
				}
				else
				{
					_validator.Setup(x => x.Validate(It.IsAny<BookingCreateCommand>())).Returns(new ValidationResult());
				}
			}
			else
			{
				ValidationResult validationResultNotValid = new ValidationResult()
				{
					Errors = new List<ValidationFailure>() { new ValidationFailure() { ErrorCode = "invalid order", ErrorMessage = "Error Message" } }
				};

				if (!booking)
				{
					_validatorOrder.Setup(x => x.Validate(It.IsAny<OrderCreateCommand>())).Returns(validationResultNotValid);
				}
				else
				{
					_validator.Setup(x => x.Validate(It.IsAny<BookingCreateCommand>())).Returns(validationResultNotValid);
				}
			}

			if (!getPartnerByCode)
			{
				_partnerService.Setup(x => x.GetPartnerByCode(It.IsAny<string>())).Returns(new PartnerDocument() { IsSync = true, CountryURL = "CountryURL" });
			}
			else
			{
				_partnerService.Setup(x => x.GetPartnerByCode(It.IsAny<string>())).Throws(new Exception());
			}

			if (!toOrderCommand)
			{
				if (!booking)
				{
					_commandMapper.Setup(x => x.ToOrderCommand(It.IsAny<OrderCreateCommand>(), It.IsAny<string>())).Returns(OrderFactory.GetOrderDocument());
				}
				else
				{
					_commandMapper.Setup(x => x.ToBookingCommand(It.IsAny<BookingCreateCommand>(), It.IsAny<PartnerCommandInfo>())).Returns(OrderFactory.GetOrderDocument());
				}
			}
			else
			{
				OrderDocument orderDocument = null;
				if (!booking)
				{
					_commandMapper.Setup(x => x.ToOrderCommand(It.IsAny<OrderCreateCommand>(), It.IsAny<string>())).Returns(orderDocument);
				}
				else
				{
					_commandMapper.Setup(x => x.ToBookingCommand(It.IsAny<BookingCreateCommand>(), It.IsAny<PartnerCommandInfo>())).Returns(orderDocument);
				}
			}

			if (!addAsync)
			{
				_ordersRepository.Setup(x => x.AddAsync(It.IsAny<OrderDocument>())).ReturnsAsync(OrderFactory.GetOrderDocument());
			}
			else
			{
				_ordersRepository.Setup(x => x.AddAsync(It.IsAny<OrderDocument>())).Throws(new CosmosException("message", new HttpStatusCode(), 1, "activityId", 2));
			}

			_masterDataService.Setup(x => x.ValidationBetweenTenants(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns(_mappingDictionary);
			_mapper.Setup(x => x.Map<PartnerOrderModel>(It.IsAny<OrderDocument>())).Returns(new PartnerOrderModel());
			_omegaServiceCommunicator.Setup(x => x.SendOrderToOmegaAPI(It.IsAny<PartnerOrderModel>())).ReturnsAsync(new PartnerOrderResponseModel());
			_campaignCosmosRepository.Setup(x => x.UpdateCampaignStock(It.IsAny<CampaignDocument>(), It.IsAny<int>())).ReturnsAsync(new CampaignDocument());

			var orderService = new Mock<OrderService>(_serviceSettings.Object, _partnerSettings, _logService.Object
				, _mapper.Object, _ordersRepository.Object, _campaignCosmosRepository.Object, _omegaServiceCommunicator.Object
				, _masterDataService.Object, _partnerService.Object, _commandMapper.Object, _validator.Object
				, _validatorOrder.Object, _mediator.Object)
			{
				CallBase = true
			};

			if (!checkIfOrderExists)
			{
				orderService.Setup(x => x.CheckIfOrderExists(It.IsAny<OrderDocument>())).Returns(false);
			}
			else
			{
				orderService.Setup(x => x.CheckIfOrderExists(It.IsAny<OrderDocument>())).Returns(true);
			}

			if (!createOrderInternally)
			{
				orderService.Setup(x => x.CreateOrderInternally(It.IsAny<OrderDocument>())).Returns(OrderFactory.GetOrderDocument());
			}

			if (!booking)
			{
				orderService.Setup(x => x.ValidateValidValues(It.IsAny<OrderCreateCommand>(), It.IsAny<string>())).Returns(Task.CompletedTask);
			}

			orderService.Setup(x => x.GetMasterData(It.IsAny<string>(), It.IsAny<string>())).Returns(_mappingDictionary);
			orderService.Setup(x => x.ProcessOrderPartnerAsync(It.IsAny<OrderDocument>(), It.IsAny<CampaignDocument>(), It.IsAny<string>(), It.IsAny<bool>())).ReturnsAsync(OrderFactory.GetPartnerOrderResponseModel());

			return orderService;
		}

		#region Order
		[Fact]
		public async Task CreateOrder_WithCorrectOrderCreateCommand_ShouldReturnPartnerOrderResponseModel()
		{
			//Arrange            
			var orderService = CreateDefaultServices();

			//Act
			var result = await orderService.Object.CreateOrder(_orderCreateCommand);

			//Assert 
			result.Should().BeOfType(typeof(PartnerOrderResponseModel));
		}

		[Fact]
		public async Task CreateOrder_WithgetCampaignById_ShouldReturnException()
		{
			//Arrange            
			var orderService = CreateDefaultServices(getCampaignById: true);

			//Act
			Func<Task> act = async () => await orderService.Object.CreateOrder(_orderCreateCommand);

			//Assert 
			await act.Should().ThrowAsync<Exception>();
		}

		[Fact]
		public async Task CreateOrder_WithNotValidatorOrder_ShouldReturnOmegaValidationException()
		{
			//Arrange            
			var orderService = CreateDefaultServices(validateOrder: true);

			//Act
			Func<Task> act = async () => await orderService.Object.CreateOrder(_orderCreateCommand);

			//Assert 
			await act.Should().ThrowAsync<OmegaValidationException>();
		}

		[Fact]
		public async Task CreateOrder_WithGetPartnerByCodeException_ShouldReturnException()
		{
			//Arrange            
			var orderService = CreateDefaultServices(getPartnerByCode: true);

			//Act
			Func<Task> act = async () => await orderService.Object.CreateOrder(_orderCreateCommand);

			//Assert 
			await act.Should().ThrowAsync<Exception>();
		}

		[Fact]
		public async Task CreateOrder_WithToOrderCommandNull_ShouldReturnException()
		{
			//Arrange            
			var orderService = CreateDefaultServices(toOrderCommand: true);

			//Act
			Func<Task> act = async () => await orderService.Object.CreateOrder(_orderCreateCommand);

			//Assert 
			await act.Should().ThrowAsync<ArgumentException>();
		}

		[Fact]
		public void CreateOrderInternally_WithToOrderDocument_ShouldReturnOrderDocument()
		{
			//Arrange            
			var orderService = CreateDefaultServices(createOrderInternally: true);

			//Act
			var result = orderService.Object.CreateOrderInternally(OrderFactory.GetOrderDocument());

			//Assert 
			result.Should().BeOfType(typeof(OrderDocument));
		}


		[Fact]
		public void CreateOrderInternally_WithCheckIfOrderExistsIsTrue_ShouldReturnInvalidOperationException()
		{
			//Arrange            
			var orderService = CreateDefaultServices(createOrderInternally: true, checkIfOrderExists: true);

			//Act
			Action act = () => orderService.Object.CreateOrderInternally(OrderFactory.GetOrderDocument());

			//Assert 
			act.Should().Throw<InvalidOperationException>();
		}

		[Fact]
		public void CreateOrderInternally_WithAddAsyncIsTrue_ShouldReturnInvalidOperationCosmosException()
		{
			//Arrange            
			var orderService = CreateDefaultServices(createOrderInternally: true, addAsync: true);

			//Act
			Action act = () => orderService.Object.CreateOrderInternally(OrderFactory.GetOrderDocument());

			//Assert 
			act.Should().Throw<CosmosException>();
		}
		#endregion Order


		#region Booking

		[Fact]
		public async Task CreateOrder_Booking_WithCorrectBookingCreateCommand_ShouldReturnPartnerOrderResponseModel()
		{
			//Arrange            
			var orderService = CreateDefaultServices(booking: true);

			//Act
			var result = await orderService.Object.CreateOrder(_bookingCreateCommand);

			//Assert 
			result.Should().BeOfType(typeof(PartnerOrderResponseModel));
		}

		[Fact]
		public async Task CreateOrder_Booking_WithGetCampaignByIdException_ShouldReturnException()
		{
			//Arrange            
			var orderService = CreateDefaultServices(booking: true, getCampaignById: true);

			//Act
			Func<Task> act = async () => await orderService.Object.CreateOrder(_bookingCreateCommand);

			//Assert 
			await act.Should().ThrowAsync<Exception>();
		}

		[Fact]
		public async Task CreateOrder_Booking_WithValidateOrderOmegaValidationException_ShouldReturnOmegaValidationException()
		{
			//Arrange            
			var orderService = CreateDefaultServices(booking: true, validateOrder: true);

			//Act
			Func<Task> act = async () => await orderService.Object.CreateOrder(_bookingCreateCommand);

			//Assert 
			await act.Should().ThrowAsync<OmegaValidationException>();
		}

		[Fact]
		public async Task CreateOrder_Booking_WithGetPartnerByCodeException_ShouldReturnException()
		{
			//Arrange            
			var orderService = CreateDefaultServices(booking: true, getPartnerByCode: true);

			//Act
			Func<Task> act = async () => await orderService.Object.CreateOrder(_bookingCreateCommand);

			//Assert 
			await act.Should().ThrowAsync<Exception>();
		}

		[Fact]
		public async Task CreateOrder_Booking_WithToOrderCommandNull_ShouldReturnException()
		{
			//Arrange            
			var orderService = CreateDefaultServices(booking: true, toOrderCommand: true);

			//Act
			Func<Task> act = async () => await orderService.Object.CreateOrder(_bookingCreateCommand);

			//Assert 
			await act.Should().ThrowAsync<ArgumentException>();
		}

		#endregion Booking
	}
}
