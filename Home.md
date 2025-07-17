Ahora necesito añadir un tests para esa validación.

Esta es la clase de tests y estos son los que hay:

using FluentAssertions;
using Ald.Omega.Dispatcher.Application.Campaigns;
using Ald.Omega.Dispatcher.Application.Campaigns.CampaignValidation;
using Ald.Omega.Dispatcher.Application.Tests.Factories;
using FluentValidation.TestHelper;
using System.Collections.Generic;
using System.Linq;
using Xunit;
using Ald.Omega.Dispatcher.Application.Campaigns.CommandValidation;
using Omega.Business.Filters;
using Omega.Business.Validation;
using MediatR;
using Moq;
using System.Threading;
using System.Threading.Tasks;
using static Omega.Business.Validation.MappingDictionary;
using System;
using Omega.Business.Extensions;
using RepositorySQLServer.Repositories;
using Ald.Omega.Dispatcher.Domain;
using System.Diagnostics.CodeAnalysis;

namespace Ald.Omega.Dispatcher.Application.Tests.CommandValidators
{
	[Trait("Level", "L0")]
	[ExcludeFromCodeCoverage]
	public class CampaignCreateCommandValidatorTest_L0
    {
        /// <summary>
        /// Campaign fluent validator 
        /// </summary>        
        private CampaignCreateCommandValidator _campaignCommandValidator;

        private const string _defaultOwner = "ES";
        private const string _defaultCampaignId = "1";
        private const string _defaultCountrySource = "ES";
        private const string _defaultCurrentOmegaId = "1";
        private const string _defaultCurrentCampaignCountryId = "1";
        private const string _defaultMarketplaceId = "LDA";
        private static List<string> _defaultSecondaryMarketplaces = new List<string>() { "CMS" };
        private const bool _defaultDraft = false;
        private static List<string> _defaultLocales = new List<string>() { "ES" };
        private Mock<IMarketplaceDelegationRepository> marketplaceDelegationRepository;


        public CampaignCreateCommandValidatorTest_L0()
        {
            marketplaceDelegationRepository = new Mock<IMarketplaceDelegationRepository>();
            var restrictionsDict = new Dictionary<string, IEnumerable<Domain.Views.RestrictionView>>();
            var restrictions = new List<Domain.Views.RestrictionView>
            {
                new Domain.Views.RestrictionView { Code = 0, Name = "MaximumCompatibleNumberSeats" },
                new Domain.Views.RestrictionView { Code = 1, Name = "NumberOfDoors" }
            };
            restrictionsDict.Add("LDA", restrictions);
            marketplaceDelegationRepository.Setup(x => x.GetMarketplaceRestrictions(It.IsAny<List<string>>(), It.IsAny<string>())).Returns(restrictionsDict);

            _campaignCommandValidator = new CampaignCreateCommandValidator(marketplaceDelegationRepository.Object);
        }

        [Theory]
        [MemberData(nameof(GetCampaignCreateCommand.GetCampaignCommandIndex), MemberType = typeof(GetCampaignCreateCommand))]
        public async Task ValidateCampaignCreateCommandAsync(int i)
        {
            //Arrange
            var input = GetCampaignCreateCommand.CampaignCommandsUsesCases[i];
            var campaignCreateCommand = (CampaignCreateCommand)input[0];
            var resultIsValidexpected = (bool)input[1];
            var errorCodeListExpected = (List<string>)input[2];
            var errorMessageListExpected = (List<string>)input[3];

            //Act
            var result = await _campaignCommandValidator.TestValidateAsync(campaignCreateCommand);

            //Assert                                 
            result.IsValid.Should().Be(resultIsValidexpected);
            if (result.Errors?.Any() ?? false)
            {
                for (int index = 0; index < errorMessageListExpected.Count; index++)
                {
                    result.Errors[0].ErrorCode.Should().Be(errorCodeListExpected[index].ToString());
                    result.Errors[0].ErrorMessage.Should().Be(errorMessageListExpected[index].ToString());
                }
            }
        }


        [Theory]
        [InlineData(null, null, true, _defaultCampaignId, _defaultCountrySource, _defaultMarketplaceId)]
        [InlineData("CampaignId", "The 'CampaignId' length cannot be greater than 40 chararcters.", false, "123456789011234567890123456789011234567890123456789011234567890123456789011234567890", _defaultCountrySource, _defaultMarketplaceId)]
        [InlineData("CampaignId", "The 'CampaignId' field is required.", false, null, _defaultCountrySource, _defaultMarketplaceId)]
        [InlineData("MarketplaceId", "The 'MarketplaceId' field is required.", false, _defaultCampaignId, _defaultCountrySource, null)]
        public async Task ValidateCampaignCreateCommandWithValidaValues(string errorCodeExpected, string errorMessageExpected, bool isValidexpected, string campaignId = _defaultCampaignId, string countrySource = _defaultCountrySource, string marketplaceId = _defaultMarketplaceId)
        {
            //Arrange
            Mock<IMediator> mediatrMock = new Mock<IMediator>();
            mediatrMock.Setup(m =>
                m.Send(It.IsAny<VehicleValidationCommand>(),
                    It.IsAny<CancellationToken>())).ReturnsAsync(new Dictionary<string, List<string>>());

            var validateValue = new ValidateValue(GetMappingDictionary(_defaultCountrySource, _defaultMarketplaceId));
            var sut = new MetadataCommandValidatorHandler(mediatrMock.Object);
            var vehicleCommandValidatorHandler = new VehicleCommandValidatorHandler();
            var pricingCommandValidatorHandler = new PricingCommandValidatorHandler();
            CampaignCreateCommand campaignCreateCommand = CampaignCommandsFactory.GetValidOmegaCampaign(campaignId, countrySource, marketplaceId);
            var validationCommand = new MetadataValidationCommand(campaignCreateCommand.Metadata, validateValue);
            var validationVehicleCommand = new VehicleValidationCommand(campaignCreateCommand.Metadata.Vehicle, validateValue);
            var validationPricingCommand = new PricingValidationCommand(campaignCreateCommand.Pricings, validateValue);

            //Act
            var result = await _campaignCommandValidator.TestValidateAsync(campaignCreateCommand);

            Dictionary<string, List<string>> listOfErrors = new Dictionary<string, List<string>>();
            //Assert                                 
            result.IsValid.Should().Be(isValidexpected);
            if (!result.IsValid)
            {
                foreach (var error in result.Errors)
                {
                    listOfErrors.AddItem(error.ErrorCode, error.ErrorMessage);
                }
                //Assert     
                if (result.Errors?.Any() ?? false)
                {
                    result.Errors[0].ErrorCode.Should().Be(errorCodeExpected);
                    result.Errors[0].ErrorMessage.Should().Be(errorMessageExpected);
                }
            }
            else
            {
                var metadataErrors = await sut.Handle(validationCommand);
                var vehicleErrors = await vehicleCommandValidatorHandler.Handle(validationVehicleCommand);
                var pricingsErrors = await pricingCommandValidatorHandler.Handle(validationPricingCommand);
                listOfErrors.AddRange(metadataErrors);
                listOfErrors.AddRange(vehicleErrors);
                listOfErrors.AddRange(pricingsErrors);
                listOfErrors.Should().BeEmpty();
            }
        }
        [Fact]
        public async Task ValidateCampaignWithValidationError()
        {
            //Arrange
            Mock<IMediator> mediatrMock = new Mock<IMediator>();
            mediatrMock.Setup(m =>
                m.Send(It.IsAny<VehicleValidationCommand>(),
                    It.IsAny<CancellationToken>())).ReturnsAsync(new Dictionary<string, List<string>>());

            var validateValue = new ValidateValue(GetMappingDictionary(_defaultCountrySource, _defaultMarketplaceId));
            var sut = new MetadataCommandValidatorHandler(mediatrMock.Object);
            var vehicleCommandValidatorHandler = new VehicleCommandValidatorHandler();
            var pricingCommandValidatorHandler = new PricingCommandValidatorHandler();
            CampaignCreateCommand campaignCreateCommand = CampaignCommandsFactory.GetValidOmegaCampaign(Guid.NewGuid().ToString(), "ES", "LDA");
            var validationCommand = new MetadataValidationCommand(campaignCreateCommand.Metadata, validateValue);
            var validationVehicleCommand = new VehicleValidationCommand(campaignCreateCommand.Metadata.Vehicle, validateValue);
            var validationPricingCommand = new PricingValidationCommand(campaignCreateCommand.Pricings, validateValue);
            campaignCreateCommand.Metadata.ConditionType = "Fake";
            campaignCreateCommand.Metadata.SubconditionType = "Fake";


            //Act
            var result = await _campaignCommandValidator.TestValidateAsync(campaignCreateCommand);

            Dictionary<string, List<string>> listOfErrors = new Dictionary<string, List<string>>();
            //Assert                                 
            result.IsValid.Should().Be(true);
            var metadataErrors = await sut.Handle(validationCommand);
            var vehicleErrors = await vehicleCommandValidatorHandler.Handle(validationVehicleCommand);
            var pricingsErrors = await pricingCommandValidatorHandler.Handle(validationPricingCommand);
            listOfErrors.AddRange(metadataErrors);
            listOfErrors.AddRange(vehicleErrors);
            listOfErrors.AddRange(pricingsErrors);
            listOfErrors.Should().ContainKeys(nameof(campaignCreateCommand.Metadata.ConditionType), nameof(campaignCreateCommand.Metadata.SubconditionType));

        }

        [Fact]
        public async Task ValidateNoDuplicateMarketplacesAsync()
        {
            //Arrange
            var campaignCreateCommand = CampaignCommandsFactory.GetCampaignCreateCommand(campaignId: "123",
                                                                                    aSIN: null,
                                                                                    countrySource: _defaultCountrySource,
                                                                                    marketplaceId: "LDA",
                                                                                    secondaryMarketplaces: new List<string>() { "LDA", "CMS" },
                                                                                    draft: _defaultDraft,
                                                                                    locales: _defaultLocales,
                                                                                    owner: _defaultOwner,
                                                                                    pricingsCommand: PricingCreateCommandFactory.GetDefaultPricingCommand(),
                                                                                    imageCommand: ImageCreateCommandFactory.GetDefaultImageCreateCommand(ImageCreateCommandFactory.GetDefaultImagesCommand(), ImageCreateCommandFactory.GetDefaultOtherImagesCommand(), _defaultCountrySource),
                                                                                    metadataCommand: MetadataCommandFactory.GetMetadataCommand(vehicle: VehicleCommandFactory.GetDefaultVehicleCommand(vehicleSKUCommand: new VehicleSKUCommand(vehicleId: "0", vin: "-", plateNumber: null))),
                                                                                    dateCommand: DateCreateCommandFactory.GetDefaultDateCreateCommand(),
                                                                                    stockCommand: StockCreateCommandFactory.GetStockCreateCommandFactory(),
                                                                                    currentCampaignDataCommand: null);

            //Act
            var result = await _campaignCommandValidator.TestValidateAsync(campaignCreateCommand);

            //Assert
            result.IsValid.Should().Be(false);
            result.Errors[0].ErrorCode.Should().Be("Marketplaces");
            result.Errors[0].ErrorMessage.Should().Be("The marketplace 'LDA' is duplicated.");

        }

        private static MappingDictionary GetMappingDictionary(string owner, string marketplaceId)
        {
            var values = new List<MappingValue> {
                new MappingValue(){Field = FieldType.acceleration_unit_of_measure, OriginValue = "0 to 100 kmh",Value = "0to100kph"},
                new MappingValue(){Field = FieldType.body_style, OriginValue = "Coupé", Value = "coupe"},
                new MappingValue(){Field = FieldType.body_style, OriginValue = "Familiar", Value = "st_wagon"},
                new MappingValue(){Field = FieldType.body_style, OriginValue = "Crossover", Value = "Crossover"},
                new MappingValue(){Field = FieldType.brand, OriginValue = "FORD", Value = "FORD"},
                new MappingValue(){Field = FieldType.offering_condition, OriginValue = "NEW", Value = "new"},
                new MappingValue(){Field = FieldType.offering_subcondition, OriginValue = "NEW", Value = "new"},
                new MappingValue(){Field = FieldType.co2_emission_unit_of_measure, OriginValue = "Grams per kilometer", Value = "gkm"},
                new MappingValue(){Field = FieldType.color_map, OriginValue = "Negro", Value = "white"},
                new MappingValue(){Field = FieldType.currency, OriginValue = "EUR", Value = "eur"},
                new MappingValue(){Field = FieldType.drive_system, OriginValue = "Tracción cuatro ruedas permanente", Value = "direct"},
                new MappingValue(){Field = FieldType.drive_system, OriginValue = "Tracción delantera", Value = "front"},
                new MappingValue(){Field = FieldType.engine_displacement_unit_of_measure, OriginValue = "Liters", Value = "l"},
                new MappingValue(){Field = FieldType.engine_displacement_unit_of_measure, OriginValue = "Cubic centimeters", Value = "cc"},
                new MappingValue(){Field = FieldType.fuel_type, OriginValue = "Eléctrico", Value = "electric"},
                new MappingValue(){Field = FieldType.fuel_type, OriginValue = "Gasolina", Value = "petrol"},
                new MappingValue(){Field = FieldType.fuel_type, OriginValue = "Diesel", Value = "diesel"},
                new MappingValue(){Field = FieldType.fuel_capacity_unit_of_measure, OriginValue = "Liters", Value = "l"},
                new MappingValue(){Field = FieldType.fuel_economy_city_unit_of_measure, OriginValue = "Liters per 100 kilometers", Value = "lp100km"},
                new MappingValue(){Field = FieldType.fuel_economy_combined_unit_of_measure, OriginValue = "Liters per 100 kilometers", Value = "lp100km"},
                new MappingValue(){Field = FieldType.fuel_economy_highway_unit_of_measure, OriginValue = "Liters per 100 kilometers", Value = "lp100km"},
                new MappingValue(){Field = FieldType.interior_color_map, OriginValue = "Negro", Value = "black"},
                new MappingValue(){Field = FieldType.item_dimensions_unit_of_measure, OriginValue = "MM", Value = "mm"},
                new MappingValue(){Field = FieldType.item_weight_unit_of_measure, OriginValue = "KG", Value = "kg"},
                new MappingValue(){Field = FieldType.maximum_speed_unit_of_measure, OriginValue = "KPH", Value = "kmh"},
                new MappingValue(){Field = FieldType.mileage_unit_of_measure, OriginValue = "KM", Value = "km"},
                new MappingValue(){Field = FieldType.storage_volume_unit_of_measure, OriginValue = "Cubic centimeters", Value = "cc"},
                new MappingValue(){Field = FieldType.storage_volume_unit_of_measure, OriginValue = "Liters", Value = "l"},
                new MappingValue(){Field = FieldType.torque_unit_of_measure, OriginValue = "nm", Value = "nm"},
                new MappingValue(){Field = FieldType.transmission_type, OriginValue = "Cambio de marchas semi-automático", Value = "semiautomatic"},
                new MappingValue(){Field = FieldType.transmission_type, OriginValue = "Cambio de marchas manual", Value = "manual"},
                new MappingValue(){Field = FieldType.transmission_type, OriginValue = "Otros", Value = "other"},
                new MappingValue(){Field = FieldType.wheelbase_unit_of_measure, OriginValue = "MM", Value = "MM"},
                new MappingValue(){Field = FieldType.financeMode, OriginValue = "leasing", Value = "leasing"},
                new MappingValue(){Field = FieldType.location, OriginValue = "57713", Value ="MADRID_LEGANES"},
                new MappingValue(){Field = FieldType.environmentalDescription, OriginValue = "E5", Value = "euro5"}
            };

            return new MappingDictionary(owner, marketplaceId, values);
        }
        public class GetCampaignCreateCommand
        {
            public static readonly List<object[]> CampaignCommandsUsesCases = new List<object[]>
            {
                new object[] {CampaignCommandsFactory.GetCampaignCreateCommand(campaignId: "123",
                                                                                    aSIN: null,
                                                                                    countrySource: _defaultCountrySource,
                                                                                    marketplaceId: _defaultMarketplaceId,
                                                                                    secondaryMarketplaces: _defaultSecondaryMarketplaces,
                                                                                    draft: _defaultDraft,
                                                                                    locales: _defaultLocales,
                                                                                    owner: _defaultOwner,
                                                                                    pricingsCommand: PricingCreateCommandFactory.GetDefaultPricingCommand(),
                                                                                    imageCommand: ImageCreateCommandFactory.GetDefaultImageCreateCommand(ImageCreateCommandFactory.GetDefaultImagesCommand(), ImageCreateCommandFactory.GetDefaultOtherImagesCommand(), _defaultCountrySource),
                                                                                    metadataCommand: MetadataCommandFactory.GetMetadataCommand(vehicle: VehicleCommandFactory.GetDefaultVehicleCommand(vehicleSKUCommand: new VehicleSKUCommand(vehicleId: "0", vin: "-", plateNumber: null))),
                                                                                    dateCommand: DateCreateCommandFactory.GetDefaultDateCreateCommand(),
                                                                                    stockCommand: StockCreateCommandFactory.GetStockCreateCommandFactory(),
                                                                                    currentCampaignDataCommand: null)
                                , true
                                , new List<string> { }
                                , new List<string> { }
                },
                new object[] {CampaignCommandsFactory.GetCampaignCreateCommand(campaignId: _defaultCampaignId,
                                                                                    aSIN: null,
                                                                                    countrySource: _defaultCountrySource,
                                                                                    marketplaceId: _defaultMarketplaceId,
                                                                                    secondaryMarketplaces: _defaultSecondaryMarketplaces,
                                                                                    draft: _defaultDraft,
                                                                                    locales: new List<string>(){ "ES", "ES"},
                                                                                    owner: _defaultOwner,
                                                                                    pricingsCommand: PricingCreateCommandFactory.GetDefaultPricingCommand(),
                                                                                    imageCommand: ImageCreateCommandFactory.GetDefaultImageCreateCommand(ImageCreateCommandFactory.GetDefaultImagesCommand(), ImageCreateCommandFactory.GetDefaultOtherImagesCommand(), _defaultCountrySource),
                                                                                    metadataCommand: MetadataCommandFactory.GetMetadataCommand(vehicle: VehicleCommandFactory.GetDefaultVehicleCommand(vehicleSKUCommand: new VehicleSKUCommand(vehicleId: "0", vin: "-", plateNumber: null))),
                                                                                    dateCommand: DateCreateCommandFactory.GetDefaultDateCreateCommand(),
                                                                                    stockCommand: StockCreateCommandFactory.GetStockCreateCommandFactory(),
                                                                                    currentCampaignDataCommand: null)
                                , false
                                , new List<string> { "locale"  }
                                , new List<string> { "Same locale 'ES' into multiple i18Items."  }
                },
                new object[] {CampaignCommandsFactory.GetCampaignCreateCommand(campaignId: _defaultCampaignId,
                                                                                    aSIN: null,
                                                                                    countrySource: _defaultCountrySource,
                                                                                    marketplaceId: "Mock",
                                                                                    secondaryMarketplaces: new List<string>(){ "LDA", "CMS"},
                                                                                    draft: _defaultDraft,
                                                                                    locales: _defaultLocales,
                                                                                    owner: _defaultOwner,
                                                                                    pricingsCommand: PricingCreateCommandFactory.GetDefaultPricingCommand(),
                                                                                    imageCommand: ImageCreateCommandFactory.GetDefaultImageCreateCommand(ImageCreateCommandFactory.GetDefaultImagesCommand(), ImageCreateCommandFactory.GetDefaultOtherImagesCommand(), _defaultCountrySource),
                                                                                    metadataCommand: MetadataCommandFactory.GetMetadataCommand(vehicle: VehicleCommandFactory.GetDefaultVehicleCommand(vehicleSKUCommand: new VehicleSKUCommand(vehicleId: "0", vin: "-", plateNumber: null))),
                                                                                    dateCommand: DateCreateCommandFactory.GetDefaultDateCreateCommand(),
                                                                                    stockCommand: StockCreateCommandFactory.GetStockCreateCommandFactory(),
                                                                                    currentCampaignDataCommand: null)
                                , false
                                , new List<string> { "Marketplaces" }
                                , new List<string> { "Amazon cannot be used with other marketplaces." }
                },
                new object[] {CampaignCommandsFactory.GetCampaignCreateCommand(campaignId: _defaultCampaignId,
                                                                                    aSIN: null,
                                                                                    countrySource: _defaultCountrySource,
                                                                                    marketplaceId: "Mock",
                                                                                    secondaryMarketplaces: null,
                                                                                    draft: _defaultDraft,
                                                                                    locales: _defaultLocales,
                                                                                    owner: _defaultOwner,
                                                                                    pricingsCommand: PricingCreateCommandFactory.GetDefaultPricingCommand(),
                                                                                    imageCommand: ImageCreateCommandFactory.GetDefaultImageCreateCommand(ImageCreateCommandFactory.GetDefaultImagesCommand(), ImageCreateCommandFactory.GetDefaultOtherImagesCommand(), _defaultCountrySource),
                                                                                    metadataCommand: MetadataCommandFactory.GetMetadataCommand(vehicle: VehicleCommandFactory.GetDefaultVehicleCommand(vehicleSKUCommand: new VehicleSKUCommand(vehicleId: "0", vin: "-", plateNumber: null))),
                                                                                    dateCommand: DateCreateCommandFactory.GetDefaultDateCreateCommand(),
                                                                                    stockCommand: StockCreateCommandFactory.GetStockCreateCommandFactory())
                                , true
                                , null
                                , null
                },
                new object[] {CampaignCommandsFactory.GetCampaignCreateCommand(campaignId: _defaultCampaignId,
                                                                                    aSIN: null,
                                                                                    countrySource: _defaultCountrySource,
                                                                                    marketplaceId: "LDA",
                                                                                    secondaryMarketplaces: new List<string>(){ "LDA", "CMS"},
                                                                                    draft: _defaultDraft,
                                                                                    locales: _defaultLocales,
                                                                                    owner: _defaultOwner,
                                                                                    pricingsCommand: PricingCreateCommandFactory.GetDefaultPricingCommand(),
                                                                                    imageCommand: ImageCreateCommandFactory.GetDefaultImageCreateCommand(ImageCreateCommandFactory.GetDefaultImagesCommand(), ImageCreateCommandFactory.GetDefaultOtherImagesCommand(), _defaultCountrySource),
                                                                                    metadataCommand: MetadataCommandFactory.GetMetadataCommand(vehicle: VehicleCommandFactory.GetDefaultVehicleCommand(vehicleSKUCommand: new VehicleSKUCommand(vehicleId: "0", vin: "-", plateNumber: null))),
                                                                                    dateCommand: DateCreateCommandFactory.GetDefaultDateCreateCommand(),
                                                                                    stockCommand: StockCreateCommandFactory.GetStockCreateCommandFactory(),
                                                                                    currentCampaignDataCommand: null)
                                , false
                                , new List<string> { "Marketplaces" }
                                , new List<string> { "The marketplace 'LDA' is duplicated." }
                },
                new object[] {CampaignCommandsFactory.GetCampaignCreateCommand(campaignId: "123456789011234567890123456789011234567890123456789011234567890123456789011234567890",
                                                                                    aSIN: null,
                                                                                    countrySource: _defaultCountrySource,
                                                                                    marketplaceId: _defaultMarketplaceId,
                                                                                    secondaryMarketplaces: _defaultSecondaryMarketplaces,
                                                                                    draft: _defaultDraft,
                                                                                    locales: _defaultLocales,
                                                                                    owner: _defaultOwner,
                                                                                    pricingsCommand: PricingCreateCommandFactory.GetDefaultPricingCommand(),
                                                                                    imageCommand: ImageCreateCommandFactory.GetDefaultImageCreateCommand(ImageCreateCommandFactory.GetDefaultImagesCommand(), ImageCreateCommandFactory.GetDefaultOtherImagesCommand(), _defaultCountrySource),
                                                                                    metadataCommand: MetadataCommandFactory.GetMetadataCommand(vehicle: VehicleCommandFactory.GetDefaultVehicleCommand(vehicleSKUCommand: new VehicleSKUCommand(vehicleId: "0", vin: "-", plateNumber: null))),
                                                                                    dateCommand: DateCreateCommandFactory.GetDefaultDateCreateCommand(),
                                                                                    stockCommand: StockCreateCommandFactory.GetStockCreateCommandFactory(),
                                                                                    currentCampaignDataCommand: null)
                                , false
                                , new List<string> { "CampaignId" }
                                , new List<string> { "The 'CampaignId' length cannot be greater than 40 chararcters." }
                },
                new object[] {CampaignCommandsFactory.GetCampaignCreateCommand(campaignId: null,
                                                                                    aSIN: null,
                                                                                    countrySource: _defaultCountrySource,
                                                                                    marketplaceId: _defaultMarketplaceId,
                                                                                    secondaryMarketplaces: _defaultSecondaryMarketplaces,
                                                                                    draft: _defaultDraft,
                                                                                    locales: _defaultLocales,
                                                                                    owner: _defaultOwner,
                                                                                    pricingsCommand: PricingCreateCommandFactory.GetDefaultPricingCommand(),
                                                                                    imageCommand: ImageCreateCommandFactory.GetDefaultImageCreateCommand(ImageCreateCommandFactory.GetDefaultImagesCommand(), ImageCreateCommandFactory.GetDefaultOtherImagesCommand(), _defaultCountrySource),
                                                                                    metadataCommand: MetadataCommandFactory.GetMetadataCommand(vehicle: VehicleCommandFactory.GetDefaultVehicleCommand(vehicleSKUCommand: new VehicleSKUCommand(vehicleId: "0", vin: "-", plateNumber: null))),
                                                                                    dateCommand: DateCreateCommandFactory.GetDefaultDateCreateCommand(),
                                                                                    stockCommand: StockCreateCommandFactory.GetStockCreateCommandFactory(),
                                                                                    currentCampaignDataCommand: null)
                                , false
                                , new List<string> { "CampaignId" }
                                , new List<string> { "The 'CampaignId' field is required." }
                },
                new object[] {CampaignCommandsFactory.GetCampaignCreateCommand(campaignId: _defaultCampaignId,
                                                                                    aSIN: null,
                                                                                    countrySource: null,
                                                                                    marketplaceId: _defaultMarketplaceId,
                                                                                    secondaryMarketplaces: _defaultSecondaryMarketplaces,
                                                                                    draft: _defaultDraft,
                                                                                    locales: _defaultLocales,
                                                                                    owner: _defaultOwner,
                                                                                    pricingsCommand: PricingCreateCommandFactory.GetDefaultPricingCommand(),
                                                                                    imageCommand: ImageCreateCommandFactory.GetDefaultImageCreateCommand(ImageCreateCommandFactory.GetDefaultImagesCommand(), ImageCreateCommandFactory.GetDefaultOtherImagesCommand(), _defaultCountrySource),
                                                                                    metadataCommand: MetadataCommandFactory.GetMetadataCommand(vehicle: VehicleCommandFactory.GetDefaultVehicleCommand(vehicleSKUCommand: new VehicleSKUCommand(vehicleId: "0", vin: "-", plateNumber: null))),
                                                                                    dateCommand: DateCreateCommandFactory.GetDefaultDateCreateCommand(),
                                                                                    stockCommand: StockCreateCommandFactory.GetStockCreateCommandFactory(),
                                                                                    currentCampaignDataCommand: null)
                                , false
                                , new List<string> { "CountrySource" }
                                , new List<string> { "The 'CountrySource' field is required." }
                }
            };

            public static IEnumerable<object[]> GetCampaignCommandIndex
            {
                get
                {
                    List<object[]> tmp = new List<object[]>();
                    for (int i = 0; i < CampaignCommandsUsesCases.Count; i++)
                        tmp.Add(new object[] { i });
                    return tmp;
                }
            }
        }
    }
}


Me generas uno para validar el caso ok y el caso ko de la validación?