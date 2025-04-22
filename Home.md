Al final ha quedado así:

public async Task<Dictionary<string, List<string>>> Handle(VehicleValidationCommand request, CancellationToken cancellationToken = default)
{
    var result = new Dictionary<string, List<string>>();

    result.AddRange(ValidateMandatoryValues(request.VehicleCommand, request.ValidationValues));

    result.AddRange(ValidateMandatoryUnitPairs(request.VehicleCommand, request.ValidationValues));

    var resultValidateValuesWithUnitOfMeasures = ValidateValuesWithUnitOfMeasures(request);
    if (resultValidateValuesWithUnitOfMeasures?.Any() ?? false)
    {
        result.AddRange(resultValidateValuesWithUnitOfMeasures);
    }
    return await Task.FromResult(result);
}

private Dictionary<string, List<string>> ValidateMandatoryValues(VehicleCommand command, ValidateValue validationValues)
{
    var result = new Dictionary<string, List<string>>();
    if (!string.IsNullOrWhiteSpace(command.BodyStyle))
    {
        if (!validationValues.IsValid(FieldType.body_style, command.BodyStyle, out var error))
        {
            result.AddItem(nameof(command.BodyStyle), error);
        }
    }

    if (!string.IsNullOrWhiteSpace(command.ColorMap))
    {
        if (!validationValues.IsValid(FieldType.color_map, command.ColorMap, out var error))
        {
            result.AddItem(nameof(command.ColorMap), error);
        }
    }
    if (!string.IsNullOrWhiteSpace(command.InteriorColor))
    {
        if (!validationValues.IsValid(FieldType.interior_color_map, command.InteriorColor, out var error))
        {
            result.AddItem(nameof(command.InteriorColor), error);
        }
    }
    if (!string.IsNullOrWhiteSpace(command.DriveSystem))
    {
        if (!validationValues.IsValid(FieldType.drive_system, command.DriveSystem, out var error))
        {
            result.AddItem(nameof(command.DriveSystem), error);
        }
    }
    if (!string.IsNullOrWhiteSpace(command.TransmissionType))
    {
        if (!validationValues.IsValid(FieldType.transmission_type, command.TransmissionType, out var error))
        {
            result.AddItem(nameof(command.TransmissionType), error);
        }
    }
    if (!string.IsNullOrWhiteSpace(command.ItemDimensionsUnitOfMeasure))
    {
        if (!validationValues.IsValid(FieldType.item_dimensions_unit_of_measure, command.ItemDimensionsUnitOfMeasure, out var error))
        {
            result.AddItem(nameof(command.ItemDimensionsUnitOfMeasure), error);
        }
    }
    if (!string.IsNullOrWhiteSpace(command.ItemWeightUnitOfMeasure))
    {
        if (!validationValues.IsValid(FieldType.item_weight_unit_of_measure, command.ItemWeightUnitOfMeasure, out var error))
        {
            result.AddItem(nameof(command.ItemWeightUnitOfMeasure), error);
        }
    }
    if (!string.IsNullOrWhiteSpace(command.CO2EmissionUnitOfMeasure))
    {
        if (!validationValues.IsValid(FieldType.co2_emission_unit_of_measure, command.CO2EmissionUnitOfMeasure, out var error))
        {
            result.AddItem(nameof(command.CO2EmissionUnitOfMeasure), error);
        }
    }
    if (!string.IsNullOrWhiteSpace(command.FuelEconomyCombinedUnitOfMeasure))
    {
        if (!validationValues.IsValid(FieldType.fuel_economy_combined_unit_of_measure, command.FuelEconomyCombinedUnitOfMeasure, out var error))
        {
            result.AddItem(nameof(command.FuelEconomyCombinedUnitOfMeasure), error);
        }
    }
    if (!string.IsNullOrWhiteSpace(command.FuelType))
    {
        if (!validationValues.IsValid(FieldType.fuel_type, command.FuelType, out var error))
        {
            result.AddItem(nameof(command.FuelType), error);
        }
    }
    if (!string.IsNullOrWhiteSpace(command.ProductTaxCode))
    {
        if (!validationValues.IsValid(FieldType.product_tax_code, command.ProductTaxCode, out var error))
        {
            result.AddItem(nameof(command.ProductTaxCode), error);
        }
    }
    if (!string.IsNullOrWhiteSpace(command.EuEnergyLabelEfficiencyClass))
    {
        if (!validationValues.IsValid(FieldType.eu_energy_label_efficiency_class, command.EuEnergyLabelEfficiencyClass, out var error))
        {
            result.AddItem(nameof(command.EuEnergyLabelEfficiencyClass), error);
        }
    }
    if (!string.IsNullOrWhiteSpace(command.Brand))
    {
        if (!validationValues.IsValid(FieldType.brand, command.Brand, out var error))
        {
            result.AddItem(nameof(command.Brand), error);
        }
    }

    if (!string.IsNullOrWhiteSpace(command.TaxHorsepowerUnitOfMeasure))
    {
        if (!command.TaxHorsepower.HasValue)
        {
            result.AddItem(nameof(command.TaxHorsepower), $"If {nameof(command.TaxHorsepowerUnitOfMeasure)} is defined this field must be defined too");
        }
    }
    else
    {
        if (command.TaxHorsepower.HasValue)
        {
            result.AddItem(nameof(command.TaxHorsepowerUnitOfMeasure), $"If {nameof(command.TaxHorsepower)} is defined this field must be defined too");
        }
    }

    return result;
}

private Dictionary<string, List<string>> ValidateMandatoryUnitPairs(VehicleCommand command, ValidateValue validationValues)
{
    var result = new Dictionary<string, List<string>>();

    if (command.ItemHeight.HasValue || command.ItemLength.HasValue || command.ItemWidth.HasValue)
    {
        if (string.IsNullOrWhiteSpace(command.ItemDimensionsUnitOfMeasure))
        {
            result.AddItem(nameof(command.ItemDimensionsUnitOfMeasure), "ItemDimensionsUnitOfMeasure is required when any of ItemHeight, ItemLength or ItemWidth are defined.");
        }
    }

    if (command.ItemWeight.HasValue)
    {
        if (string.IsNullOrWhiteSpace(command.ItemWeightUnitOfMeasure))
        {
            result.AddItem(nameof(command.ItemWeightUnitOfMeasure), "ItemWeightUnitOfMeasure is required when ItemWeight is defined.");
        }
    }

    if (command.CO2Emission.HasValue)
    {
        if (string.IsNullOrWhiteSpace(command.CO2EmissionUnitOfMeasure))
        {
            result.AddItem(nameof(command.CO2EmissionUnitOfMeasure), "CO2EmissionUnitOfMeasure is required when CO2Emission is defined.");
        }
    }

    if (command.FuelEconomyCity.HasValue)
    {
        if (string.IsNullOrWhiteSpace(command.FuelEconomyCityUnitOfMeasure))
        {
            result.AddItem(nameof(command.FuelEconomyCityUnitOfMeasure), "FuelEconomyCityUnitOfMeasure is required when FuelEconomyCity is defined.");
        }
    }

    if (command.FuelEconomyCombined.HasValue)
    {
        if (string.IsNullOrWhiteSpace(command.FuelEconomyCombinedUnitOfMeasure))
        {
            result.AddItem(nameof(command.FuelEconomyCombinedUnitOfMeasure), "FuelEconomyCombinedUnitOfMeasure is required when FuelEconomyCombined is defined.");
        }
    }

    if (command.FuelEconomyHighway.HasValue)
    {
        if (string.IsNullOrWhiteSpace(command.FuelEconomyHighwayUnitOfMeasure))
        {
            result.AddItem(nameof(command.FuelEconomyHighwayUnitOfMeasure), "FuelEconomyHighwayUnitOfMeasure is required when FuelEconomyHighway is defined.");
        }
    }

    if (!string.IsNullOrWhiteSpace(command.ServiceHistory))
    {
        if (!validationValues.IsValid(FieldType.location, command.ServiceHistory, out var error))
        {
            result.AddItem(nameof(command.ServiceHistory), error);
        }
    }

    return result;
}

private Dictionary<string, List<string>> ValidateValuesWithUnitOfMeasures(VehicleValidationCommand request)
{
    ValidationResultCustom validateValueWithUnitOfMeasure = new ValidationResultCustom();
    request.ValidationValues.ValidateUnitOfMeasure((request.VehicleCommand.Acceleration.HasValue ? request.VehicleCommand.Acceleration.Value.ToString() : string.Empty), request.VehicleCommand.AccelerationUnitOfMeasure, nameof(request.VehicleCommand.Acceleration), nameof(request.VehicleCommand.AccelerationUnitOfMeasure), FieldType.acceleration_unit_of_measure, validateValueWithUnitOfMeasure);
    request.ValidationValues.ValidateUnitOfMeasure((request.VehicleCommand.EngineDisplacement.HasValue ? request.VehicleCommand.EngineDisplacement.Value.ToString() : string.Empty), request.VehicleCommand.EngineDisplacementUnitOfMeasure, nameof(request.VehicleCommand.EngineDisplacement), nameof(request.VehicleCommand.EngineDisplacementUnitOfMeasure), FieldType.engine_displacement_unit_of_measure, validateValueWithUnitOfMeasure);
    request.ValidationValues.ValidateUnitOfMeasure((request.VehicleCommand.FuelCapacity.HasValue ? request.VehicleCommand.FuelCapacity.Value.ToString() : string.Empty), request.VehicleCommand.FuelCapacityUnitOfMeasure, nameof(request.VehicleCommand.FuelCapacity), nameof(request.VehicleCommand.FuelCapacityUnitOfMeasure), FieldType.fuel_capacity_unit_of_measure, validateValueWithUnitOfMeasure);
    request.ValidationValues.ValidateUnitOfMeasure((request.VehicleCommand.FuelEconomyCity.HasValue ? request.VehicleCommand.FuelEconomyCity.Value.ToString() : string.Empty), request.VehicleCommand.FuelEconomyCityUnitOfMeasure, nameof(request.VehicleCommand.FuelEconomyCity), nameof(request.VehicleCommand.FuelEconomyCityUnitOfMeasure), FieldType.fuel_economy_city_unit_of_measure, validateValueWithUnitOfMeasure);
    request.ValidationValues.ValidateUnitOfMeasure((request.VehicleCommand.FuelEconomyHighway.HasValue ? request.VehicleCommand.FuelEconomyHighway.Value.ToString() : string.Empty), request.VehicleCommand.FuelEconomyHighwayUnitOfMeasure, nameof(request.VehicleCommand.FuelEconomyHighway), nameof(request.VehicleCommand.FuelEconomyHighwayUnitOfMeasure), FieldType.fuel_economy_highway_unit_of_measure, validateValueWithUnitOfMeasure);
    request.ValidationValues.ValidateUnitOfMeasure((request.VehicleCommand.MaximumSpeed.HasValue ? request.VehicleCommand.MaximumSpeed.Value.ToString() : string.Empty), request.VehicleCommand.MaximumSpeedUnitOfMeasure, nameof(request.VehicleCommand.MaximumSpeed), nameof(request.VehicleCommand.MaximumSpeedUnitOfMeasure), FieldType.maximum_speed_unit_of_measure, validateValueWithUnitOfMeasure);
    request.ValidationValues.ValidateUnitOfMeasure((request.VehicleCommand.StorageVolume.HasValue ? request.VehicleCommand.StorageVolume.Value.ToString() : string.Empty), request.VehicleCommand.StorageVolumeUnitOfMeasure, nameof(request.VehicleCommand.StorageVolume), nameof(request.VehicleCommand.StorageVolumeUnitOfMeasure), FieldType.storage_volume_unit_of_measure, validateValueWithUnitOfMeasure);
    request.ValidationValues.ValidateUnitOfMeasure((request.VehicleCommand.WheelBase.HasValue ? request.VehicleCommand.WheelBase.Value.ToString() : string.Empty), request.VehicleCommand.WheelBaseUnitOfMeasure, nameof(request.VehicleCommand.WheelBase), nameof(request.VehicleCommand.WheelBaseUnitOfMeasure), FieldType.wheelbase_unit_of_measure, validateValueWithUnitOfMeasure);
    request.ValidationValues.ValidateUnitOfMeasure((request.VehicleCommand.TorqueValue.HasValue ? request.VehicleCommand.TorqueValue.Value.ToString() : string.Empty), request.VehicleCommand.TorqueUnit, nameof(request.VehicleCommand.TorqueValue), nameof(request.VehicleCommand.TorqueUnit), FieldType.torque_unit_of_measure, validateValueWithUnitOfMeasure);

    return validateValueWithUnitOfMeasure?.ErrorDescription;
    
}


Estoy viendo que hay estos tests:

using Ald.Omega.Dispatcher.Application.Campaigns;
using Ald.Omega.Dispatcher.Application.Campaigns.CommandValidation;
using Ald.Omega.Dispatcher.Application.Tests.Factories;
using FluentAssertions;
using MediatR;
using Moq;
using Omega.Business.Filters;
using Omega.Business.Validation;
using System;
using System.Collections.Generic;
using System.Text;
using System.Threading;
using System.Threading.Tasks;
using Xunit;

namespace Ald.Omega.Dispatcher.Application.Tests.CommandValidators
{
    public class CommandValidValuesTest_L0
    {
        [Fact]
        public async Task MetadataCommandValidationHandle_With_ValidationsErrors_ShouldReturnErrors()
        {
            Mock<IMediator> mediatrMock = new Mock<IMediator>();
            mediatrMock.Setup(m =>
                m.Send(It.IsAny<VehicleValidationCommand>(),
                    It.IsAny<CancellationToken>())).ReturnsAsync(new Dictionary<string, List<string>>());

            var command = CampaignCommandsFactory.GetCampaignCreateCommandToValidateValidValues();

            var validateValue = new ValidateValue(new MappingDictionary("ES","CMS",new List<MappingDictionary.MappingValue>()
            {                
                new MappingDictionary.MappingValue()
                {
                    Field = FieldType.offering_condition,
                    OriginValue = "oc_source",
                    Value = "oc_destination"
                }
            }));
            var sut = new MetadataCommandValidatorHandler(mediatrMock.Object);
            var validationCommand = new MetadataValidationCommand(command.Metadata, validateValue);
            // act
            var result = await sut.Handle(validationCommand);
            // assert
            result.Count.Should().Be(0);

            //arrange
            command.Metadata.ConditionType = "fake";
            validationCommand = new MetadataValidationCommand(command.Metadata, validateValue);
            // act
            result = await sut.Handle(validationCommand);
            // assert            
            result.Count.Should().Be(1);
        }


        [Fact]
        public async Task VehicleCommandValidationHandle_With_ValidationsErrors_ShouldReturnErrors()
        {
            //arrange
            var command = CampaignCommandsFactory.GetCampaignCreateCommandToValidateValidValues();

            var validateValue = new ValidateValue(new MappingDictionary("ES", "CMS", new List<MappingDictionary.MappingValue>()
            {
                new MappingDictionary.MappingValue()
                {
                    Field = FieldType.body_style,
                    OriginValue = "bodyStyle",
                    Value = "bd_CMS"
                }
            }));
            var sut = new VehicleCommandValidatorHandler();
            var validationCommand = new VehicleValidationCommand(command.Metadata.Vehicle, validateValue);
            // act
            var result = await sut.Handle(validationCommand);
            // assert
            result.Count.Should().Be(0);

            //arrange
            command.Metadata.Vehicle.BodyStyle = "fake";
            validationCommand = new VehicleValidationCommand(command.Metadata.Vehicle, validateValue);
            // act
            result = await sut.Handle(validationCommand);
            // assert
            result.Count.Should().Be(1);
        }
    }
}



y:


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

namespace Ald.Omega.Dispatcher.Application.Tests.CommandValidators
{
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
        //private CampaignCreateCommand.CurrentCampaignDataCommand _defaultCurrentCampaignDataCommand = new CampaignCreateCommand.CurrentCampaignDataCommand(currentCampaignCountryId: _defaultCurrentCampaignCountryId,
        //                                                                                        currentOmegaId: _defaultCurrentOmegaId,
        //                                                                                        currentCountrySource: _defaultCountrySource);
        
        public CampaignCreateCommandValidatorTest_L0()
        {
            _campaignCommandValidator = new CampaignCreateCommandValidator();
        }

        [Theory]
        [MemberData(nameof(GetCampaignCreateCommand.GetCampaignCommandIndex), MemberType = typeof(GetCampaignCreateCommand))]
        public void ValidateCampaignCreateCommand(int i)
        {
            //Arrange
            var input = GetCampaignCreateCommand.CampaignCommandsUsesCases[i];                     
            var campaignCreateCommand = (CampaignCreateCommand)input[0];
            var resultIsValidexpected = (bool)input[1];
            var errorCodeListExpected = (List<string>)input[2];
            var errorMessageListExpected = (List<string>)input[3];

            //Act
            var result = _campaignCommandValidator.TestValidate(campaignCreateCommand);

            //Assert                                 
            result.IsValid.Should().Be(resultIsValidexpected);
            if (result.Errors?.Any() ?? false)
            {
                for(int index = 0; index < errorMessageListExpected.Count; index++)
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
        public async Task ValidateCampaignCreateCommandWithValidaValues(string errorCodeExpected,string errorMessageExpected, bool isValidexpected,  string campaignId = _defaultCampaignId, string countrySource = _defaultCountrySource, string marketplaceId = _defaultMarketplaceId)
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
            var result = _campaignCommandValidator.TestValidate(campaignCreateCommand);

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
            var result = _campaignCommandValidator.TestValidate(campaignCreateCommand);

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
        public void ValidateNoDuplicateMarketplaces()
        {
            //Arrange
            var campaignCreateCommand = CampaignCommandsFactory.GetCampaignCreateCommand(campaignId: "123",
                                                                                    aSIN: null,
                                                                                    countrySource: _defaultCountrySource,
                                                                                    marketplaceId: "LDA",
                                                                                    secondaryMarketplaces: new List<string>() { "LDA", "CMS"},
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
            var result = _campaignCommandValidator.TestValidate(campaignCreateCommand);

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


Pero claro, ahora que lo he sacado a funciones, no pasan los tests. Por ejemplo este VehicleCommandValidationHandle_With_ValidationsErrors_ShouldReturnErrors, porque ahora en el Handle se llama a ValidateMandatoryUnitPairs y devuelve resultados que el test no espera.

Cómo puedo testear directamente ValidateMandatoryValues, ValidateMandatoryUnitPairs y ValidateValuesWithUnitOfMeasures?

Los métodos ya no pueden ser private?