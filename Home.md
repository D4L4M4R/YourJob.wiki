Tengo esto:

using MediatR;
using Omega.Business.Extensions;
using Omega.Business.Models.Base;
using Omega.Business.Validation;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;

namespace Ald.Omega.Dispatcher.Application.Campaigns.CommandValidation
{
    public class CampaignCreateCommandValidatorHandler : IRequestHandler<CampaignCreateValidationCommand, Dictionary<string, List<string>>>
    {
        private readonly IMediator _mediator;

        public CampaignCreateCommandValidatorHandler(IMediator mediator)
        {
            _mediator = mediator;
        }
        public async Task<Dictionary<string, List<string>>> Handle(CampaignCreateValidationCommand request, CancellationToken cancellationToken = default)
        {
            var result = new Dictionary<string, List<string>>();
            result.AddRange(await _mediator.Send(new MetadataValidationCommand(request.CampaignCreateCommand.Metadata, request.ValidationValues)).ConfigureAwait(false));
            result.AddRange(await _mediator.Send(new PricingValidationCommand(request.CampaignCreateCommand.Pricings, request.ValidationValues)).ConfigureAwait(false));
            return result;
        }
    }   

    public class MetadataCommandValidatorHandler : IRequestHandler<MetadataValidationCommand, Dictionary<string, List<string>>>
    {
        private readonly IMediator _mediator;
        public MetadataCommandValidatorHandler(IMediator mediator)
        {
            _mediator = mediator;
        }
        public async Task<Dictionary<string, List<string>>> Handle(MetadataValidationCommand request, CancellationToken cancellationToken = default)
        {
            var result = new Dictionary<string, List<string>>();
            if (!string.IsNullOrWhiteSpace(request.MetadataCommand.ConditionType))
            {
                if (!request.ValidationValues.IsValid(FieldType.offering_condition, request.MetadataCommand.ConditionType, out var error))
                {
                    result.AddItem(nameof(request.MetadataCommand.ConditionType), error);
                }
            }
            if (!string.IsNullOrWhiteSpace(request.MetadataCommand.SubconditionType))
            {
                if (!request.ValidationValues.IsValid(FieldType.offering_subcondition, request.MetadataCommand.SubconditionType, out var error))
                {
                    result.AddItem(nameof(request.MetadataCommand.SubconditionType), error);
                }
            }
            if (!string.IsNullOrWhiteSpace(request.MetadataCommand.MileageUnitOfMeasure))
            {
                if (!request.ValidationValues.IsValid(FieldType.mileage_unit_of_measure, request.MetadataCommand.MileageUnitOfMeasure, out var error))
                {
                    result.AddItem(nameof(request.MetadataCommand.MileageUnitOfMeasure), error);
                }
            }
            if (!string.IsNullOrWhiteSpace(request.MetadataCommand.Currency))
            {
                if (!request.ValidationValues.IsValid(FieldType.currency, request.MetadataCommand.Currency, out var error))
                {
                    result.AddItem(nameof(request.MetadataCommand.Currency), error);
                }
            }
            if (!string.IsNullOrWhiteSpace(request.MetadataCommand.WarrantyDurationUnitOfMeasure))
            {
                if (!request.ValidationValues.IsValid(FieldType.warranty_duration_unit_of_measure, request.MetadataCommand.WarrantyDurationUnitOfMeasure, out var error))
                {
                    result.AddItem(nameof(request.MetadataCommand.WarrantyDurationUnitOfMeasure), error);
                }
            }
            result.AddRange(await _mediator.Send(new VehicleValidationCommand(request.MetadataCommand.Vehicle, request.ValidationValues)).ConfigureAwait(false));            
            return result;
        }
    }
    public class PricingCommandValidatorHandler : IRequestHandler<PricingValidationCommand, Dictionary<string, List<string>>>
    {       
        public PricingCommandValidatorHandler()
        {
            
        }
        public async Task<Dictionary<string, List<string>>> Handle(PricingValidationCommand request, CancellationToken cancellationToken = default)
        {
            var result = new Dictionary<string, List<string>>();
            if (request.PricingCreateCommand.Pricings?.Any()??false)
            {
                foreach (var p in request.PricingCreateCommand.Pricings)
                {
                    if (!string.IsNullOrWhiteSpace(p.AnnualMileageUnit))
                    {
                        if (!request.ValidationValues.IsValid(FieldType.mileage_unit_of_measure, p.AnnualMileageUnit, out var error))
                        {
                            result.AddItem(nameof(p.AnnualMileageUnit), $"Pricing {p.PricingId} has the following error:{error}");
                        }
                    }
                }
            }           
            return await Task.FromResult(result);
        }
    }
    public class VehicleCommandValidatorHandler : IRequestHandler<VehicleValidationCommand, Dictionary<string, List<string>>>
    {
        public VehicleCommandValidatorHandler()
        {

        }
        public async Task<Dictionary<string, List<string>>> Handle(VehicleValidationCommand request, CancellationToken cancellationToken = default)
        {
            var result = new Dictionary<string, List<string>>();
            if (!string.IsNullOrWhiteSpace(request.VehicleCommand.BodyStyle))
            {
                if (!request.ValidationValues.IsValid(FieldType.body_style, request.VehicleCommand.BodyStyle, out var error))
                {
                    result.AddItem(nameof(request.VehicleCommand.BodyStyle), error);
                }
            }

            if (!string.IsNullOrWhiteSpace(request.VehicleCommand.ColorMap))
            {
                if (!request.ValidationValues.IsValid(FieldType.color_map, request.VehicleCommand.ColorMap, out var error))
                {
                    result.AddItem(nameof(request.VehicleCommand.ColorMap), error);
                }
            }
            if (!string.IsNullOrWhiteSpace(request.VehicleCommand.InteriorColor))
            {
                if (!request.ValidationValues.IsValid(FieldType.interior_color_map, request.VehicleCommand.InteriorColor, out var error))
                {
                    result.AddItem(nameof(request.VehicleCommand.InteriorColor), error);
                }
            }
            if (!string.IsNullOrWhiteSpace(request.VehicleCommand.DriveSystem))
            {
                if (!request.ValidationValues.IsValid(FieldType.drive_system, request.VehicleCommand.DriveSystem, out var error))
                {
                    result.AddItem(nameof(request.VehicleCommand.DriveSystem), error);
                }
            }
            if (!string.IsNullOrWhiteSpace(request.VehicleCommand.TransmissionType))
            {
                if (!request.ValidationValues.IsValid(FieldType.transmission_type, request.VehicleCommand.TransmissionType, out var error))
                {
                    result.AddItem(nameof(request.VehicleCommand.TransmissionType), error);
                }
            }
            if (!string.IsNullOrWhiteSpace(request.VehicleCommand.ItemDimensionsUnitOfMeasure))
            {
                if (!request.ValidationValues.IsValid(FieldType.item_dimensions_unit_of_measure, request.VehicleCommand.ItemDimensionsUnitOfMeasure, out var error))
                {
                    result.AddItem(nameof(request.VehicleCommand.ItemDimensionsUnitOfMeasure), error);
                }
            }
            if (!string.IsNullOrWhiteSpace(request.VehicleCommand.ItemWeightUnitOfMeasure))
            {
                if (!request.ValidationValues.IsValid(FieldType.item_weight_unit_of_measure, request.VehicleCommand.ItemWeightUnitOfMeasure, out var error))
                {
                    result.AddItem(nameof(request.VehicleCommand.ItemWeightUnitOfMeasure), error);
                }
            }
            if (!string.IsNullOrWhiteSpace(request.VehicleCommand.CO2EmissionUnitOfMeasure))
            {
                if (!request.ValidationValues.IsValid(FieldType.co2_emission_unit_of_measure, request.VehicleCommand.CO2EmissionUnitOfMeasure, out var error))
                {
                    result.AddItem(nameof(request.VehicleCommand.CO2EmissionUnitOfMeasure), error);
                }
            }
            if (!string.IsNullOrWhiteSpace(request.VehicleCommand.FuelEconomyCombinedUnitOfMeasure))
            {
                if (!request.ValidationValues.IsValid(FieldType.fuel_economy_combined_unit_of_measure, request.VehicleCommand.FuelEconomyCombinedUnitOfMeasure, out var error))
                {
                    result.AddItem(nameof(request.VehicleCommand.FuelEconomyCombinedUnitOfMeasure), error);
                }
            }
            if (!string.IsNullOrWhiteSpace(request.VehicleCommand.FuelType))
            {
                if (!request.ValidationValues.IsValid(FieldType.fuel_type, request.VehicleCommand.FuelType, out var error))
                {
                    result.AddItem(nameof(request.VehicleCommand.FuelType), error);
                }
            }
            if (!string.IsNullOrWhiteSpace(request.VehicleCommand.ProductTaxCode))
            {
                if (!request.ValidationValues.IsValid(FieldType.product_tax_code, request.VehicleCommand.ProductTaxCode, out var error))
                {
                    result.AddItem(nameof(request.VehicleCommand.ProductTaxCode), error);
                }
            }
            if (!string.IsNullOrWhiteSpace(request.VehicleCommand.EuEnergyLabelEfficiencyClass))
            {
                if (!request.ValidationValues.IsValid(FieldType.eu_energy_label_efficiency_class, request.VehicleCommand.EuEnergyLabelEfficiencyClass, out var error))
                {
                    result.AddItem(nameof(request.VehicleCommand.EuEnergyLabelEfficiencyClass), error);
                }
            }
            if (!string.IsNullOrWhiteSpace(request.VehicleCommand.Brand))
            {
                if (!request.ValidationValues.IsValid(FieldType.brand, request.VehicleCommand.Brand, out var error))
                {
                    result.AddItem(nameof(request.VehicleCommand.Brand), error);
                }
            }

            if (!string.IsNullOrWhiteSpace(request.VehicleCommand.TaxHorsepowerUnitOfMeasure))
            {
                if (!request.VehicleCommand.TaxHorsepower.HasValue)
                {
                    result.AddItem(nameof(request.VehicleCommand.TaxHorsepower), $"If {nameof(request.VehicleCommand.TaxHorsepowerUnitOfMeasure)} is defined this field must be defined too");
                }
            }
            else
            {
                if (request.VehicleCommand.TaxHorsepower.HasValue)
                {
                    result.AddItem(nameof(request.VehicleCommand.TaxHorsepowerUnitOfMeasure), $"If {nameof(request.VehicleCommand.TaxHorsepower)} is defined this field must be defined too");
                }
            }
            var resultValidateValuesWithUnitOfMeasures = ValidateValuesWithUnitOfMeasures(request);
            if (resultValidateValuesWithUnitOfMeasures?.Any() ?? false)
            {
                result.AddRange(resultValidateValuesWithUnitOfMeasures);
            }
            return await Task.FromResult(result);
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
    }
}


using MediatR;
using Omega.Business.Filters;
using System.Collections.Generic;

namespace Ald.Omega.Dispatcher.Application.Campaigns.CommandValidation
{
    public class CampaignCreateValidationCommand : IRequest<Dictionary<string, List<string>>>
    {
        public CampaignCreateValidationCommand(CampaignCreateCommand campaignCreateCommand, ValidateValue validationValues)
        {
            CampaignCreateCommand = campaignCreateCommand;
            ValidationValues = validationValues;
        }

        /// <summary>
        /// Country ID for the campaign. Will be used to link to internal country offers
        /// </summary>        
        public CampaignCreateCommand CampaignCreateCommand { get; internal set; }
        /// <summary>
        /// Validation Values
        /// </summary>
        public ValidateValue ValidationValues { get; internal set; }
    }
    public class MetadataValidationCommand : IRequest<Dictionary<string, List<string>>>
    {
        public MetadataValidationCommand(MetadataCommand metadataCommand, ValidateValue validationValues)
        {
            MetadataCommand = metadataCommand;
            ValidationValues = validationValues;
        }

        /// <summary>
        /// Metadata command
        /// </summary>        
        public MetadataCommand MetadataCommand { get; internal set; }
        /// <summary>
        /// Validation Values
        /// </summary>
        public ValidateValue ValidationValues { get; internal set; } 
    }
    public class PricingValidationCommand : IRequest<Dictionary<string, List<string>>>
    {
        public PricingValidationCommand(PricingCreateCommand pricingCommand, ValidateValue validationValues)
        {
            PricingCreateCommand = pricingCommand;
            ValidationValues = validationValues;
        }

        /// <summary>
        /// Metadata command
        /// </summary>        
        public PricingCreateCommand PricingCreateCommand { get; internal set; }
        /// <summary>
        /// Validation Values
        /// </summary>
        public ValidateValue ValidationValues { get; internal set; }
    }
    public class VehicleValidationCommand : IRequest<Dictionary<string, List<string>>>
    {
        public VehicleValidationCommand(VehicleCommand vehicleCommand, ValidateValue validationValues)
        {
            VehicleCommand = vehicleCommand;
            ValidationValues = validationValues;
        }

        /// <summary>
        /// Metadata command
        /// </summary>        
        public VehicleCommand VehicleCommand { get; internal set; }
        /// <summary>
        /// Validation Values
        /// </summary>
        public ValidateValue ValidationValues { get; internal set; }     
    }
}


using System.Collections.Generic;

namespace Ald.Omega.Dispatcher.Application.Campaigns
{
    
    public class VehicleCommand : CreateCommandBase    
    {
        /// <summary>
        /// Parametless constructor
        /// </summary>
        public VehicleCommand() { }
        /// <summary>
        /// Const
        /// </summary>
        /// <param name="vehicleSKU"></param>
        /// <param name="acceleration"></param>
        /// <param name="accelerationUnitOfMeasure"></param>
        /// <param name="bodyStyle"></param>
        /// <param name="brand"></param>
        /// <param name="bulletPoints"></param>
        /// <param name="colorName"></param>
        /// <param name="colorMap"></param>
        /// <param name="configuration"></param>
        /// <param name="cO2Emission"></param>
        /// <param name="cO2EmissionUnitOfMeasure"></param>
        /// <param name="driveSystem"></param>
        /// <param name="engineDisplacement"></param>
        /// <param name="engineDisplacementUnitOfMeasure"></param>
        /// <param name="engineType"></param>
        /// <param name="environmentalDescription"></param>
        /// <param name="fuelCapacity"></param>
        /// <param name="fuelCapacityUnitOfMeasure"></param>
        /// <param name="fuelEconomyCity"></param>
        /// <param name="fuelEconomyCityUnitOfMeasure"></param>
        /// <param name="fuelEconomyHighway"></param>
        /// <param name="fuelEconomyHighwayUnitOfMeasure"></param>
        /// <param name="fuelEconomyCombined"></param>
        /// <param name="fuelEconomyCombinedUnitOfMeasure"></param>
        /// <param name="fuelType"></param>
        /// <param name="genericKeywords"></param>
        /// <param name="includedFeature"></param>
        /// <param name="indications"></param>
        /// <param name="insuranceGroup"></param>
        /// <param name="interiorColor"></param>
        /// <param name="interiorColorName"></param>
        /// <param name="itemDimensionsUnitOfMeasure"></param>
        /// <param name="itemWeightUnitOfMeasure"></param>
        /// <param name="itemHeight"></param>
        /// <param name="itemLength"></param>
        /// <param name="itemWidth"></param>
        /// <param name="itemWeight"></param>
        /// <param name="maximumCompatibleNumberSeats"></param>
        /// <param name="maximumHorsepower"></param>
        /// <param name="maximumHorsepowerUnitOfMeasure"></param>
        /// <param name="maximumOperatingDistance"></param>
        /// <param name="maximumOutputPower"></param>
        /// <param name="maximumSpeed"></param>
        /// <param name="maximumSpeedUnitOfMeasure"></param>
        /// <param name="model"></param>
        /// <param name="modelName"></param>
        /// <param name="modelYearRange"></param>
        /// <param name="numberOfDoors"></param>
        /// <param name="paymentSchedule"></param>
        /// <param name="seatMaterial"></param>
        /// <param name="specialFeatures"></param>
        /// <param name="storageVolume"></param>
        /// <param name="storageVolumeUnitOfMeasure"></param>
        /// <param name="tireType"></param>
        /// <param name="transmissionType"></param>
        /// <param name="wheels"></param>
        /// <param name="wheelMaterial"></param>
        /// <param name="wheelBase"></param>
        /// <param name="wheelBaseUnitOfMeasure"></param>
        /// <param name="year"></param>
        /// <param name="partNumber"></param>
        /// <param name="productTaxCode"></param>
        /// <param name="euEnergyLabelEfficiencyClass"></param>
        /// <param name="customAttributes"></param>
        /// <param name="options"></param>
        /// <param name="cylinderCount"></param>
        /// <param name="torqueValue"></param>
        /// <param name="torqueUnit"></param>
        /// <param name="maxTorqueRpm"></param>
        /// <param name="gearCount"></param>
        /// <param name="grossCombinationMass"></param>
        /// <param name="grossVehicleMass"></param>
        /// <param name="serviceHistory"></param>
        /// <param name="batteryInformation"></param>
        /// <param name="conditionMaintenanceInfo"></param>
        /// <param name="taxHorsepower"></param>
        /// <param name="taxHorsepowerUnitOfMeasure"></param>
        /// <param name="marketplaceId"></param>
        /// <param name="secondaryMarketplaces"></param>
        public VehicleCommand(VehicleSKUCommand vehicleSKU,
                              double? acceleration,
                              string accelerationUnitOfMeasure,
                              string bodyStyle,
                              string brand,
                              string[] bulletPoints,
                              string colorName,
                              string colorMap,
                              string configuration,
                              float? cO2Emission,
                              string cO2EmissionUnitOfMeasure,
                              string driveSystem,
                              decimal? engineDisplacement,
                              string engineDisplacementUnitOfMeasure,
                              string engineType,
                              string environmentalDescription,
                              decimal? fuelCapacity,
                              string fuelCapacityUnitOfMeasure,
                              decimal? fuelEconomyCity,
                              string fuelEconomyCityUnitOfMeasure,
                              decimal? fuelEconomyHighway,
                              string fuelEconomyHighwayUnitOfMeasure,
                              decimal? fuelEconomyCombined,
                              string fuelEconomyCombinedUnitOfMeasure,
                              string fuelType,
                              string[] genericKeywords,
                              string includedFeature,
                              string indications,
                              string insuranceGroup,
                              string interiorColor,
                              string interiorColorName,
                              string itemDimensionsUnitOfMeasure,
                              string itemWeightUnitOfMeasure,
                              decimal? itemHeight,
                              decimal? itemLength,
                              decimal? itemWidth,
                              decimal? itemWeight,
                              int? maximumCompatibleNumberSeats,
                              decimal? maximumHorsepower,
                              string maximumHorsepowerUnitOfMeasure,
                              decimal? maximumOperatingDistance,
                              string maximumOutputPower,
                              decimal? maximumSpeed,
                              string maximumSpeedUnitOfMeasure,
                              string model,
                              string modelName,
                              string modelYearRange,
                              int? numberOfDoors,
                              string paymentSchedule,
                              string seatMaterial,
                              string specialFeatures,
                              decimal? storageVolume,
                              string storageVolumeUnitOfMeasure,
                              string tireType,
                              string transmissionType,
                              string wheels,
                              string wheelMaterial,
                              decimal? wheelBase,
                              string wheelBaseUnitOfMeasure,
                              int? year,
                              string partNumber,
                              string productTaxCode,
                              string euEnergyLabelEfficiencyClass,
                              List<CustomAttributeCommand> customAttributes,
                              List<dynamic> options,
                              int? cylinderCount,
                              float? torqueValue,
                              string torqueUnit,
                              int? maxTorqueRpm,
                              int? gearCount,
                              float? grossCombinationMass,
                              float? grossVehicleMass,
                              string serviceHistory,
                              BatteryInformationCommand batteryInformation,
                              ConditionMaintenanceInfoCommand conditionMaintenanceInfo,
                              decimal? taxHorsepower,
                              string taxHorsepowerUnitOfMeasure,
                              string marketplaceId,
                              List<string> secondaryMarketplaces):base(marketplaceId, secondaryMarketplaces)
        {
            VehicleSKU = vehicleSKU;
            Acceleration = acceleration;
            AccelerationUnitOfMeasure = accelerationUnitOfMeasure;
            BodyStyle = bodyStyle;
            Brand = brand;
            BulletPoints = bulletPoints;
            ColorName = colorName;
            ColorMap = colorMap;
            Configuration = configuration;
            CO2Emission = cO2Emission;
            CO2EmissionUnitOfMeasure = cO2EmissionUnitOfMeasure;
            DriveSystem = driveSystem;
            EngineDisplacement = engineDisplacement;
            EngineDisplacementUnitOfMeasure = engineDisplacementUnitOfMeasure;
            EngineType = engineType;
            EnvironmentalDescription = environmentalDescription;
            FuelCapacity = fuelCapacity;
            FuelCapacityUnitOfMeasure = fuelCapacityUnitOfMeasure;
            FuelEconomyCity = fuelEconomyCity;
            FuelEconomyCityUnitOfMeasure = fuelEconomyCityUnitOfMeasure;
            FuelEconomyHighway = fuelEconomyHighway;
            FuelEconomyHighwayUnitOfMeasure = fuelEconomyHighwayUnitOfMeasure;
            FuelEconomyCombined = fuelEconomyCombined;
            FuelEconomyCombinedUnitOfMeasure = fuelEconomyCombinedUnitOfMeasure;
            FuelType = fuelType;
            GenericKeywords = genericKeywords;
            IncludedFeature = includedFeature;
            Indications = indications;
            InsuranceGroup = insuranceGroup;
            InteriorColor = interiorColor;
            InteriorColorName = interiorColorName;
            ItemDimensionsUnitOfMeasure = itemDimensionsUnitOfMeasure;
            ItemWeightUnitOfMeasure = itemWeightUnitOfMeasure;
            ItemHeight = itemHeight;
            ItemLength = itemLength;
            ItemWidth = itemWidth;
            ItemWeight = itemWeight;
            MaximumCompatibleNumberSeats = maximumCompatibleNumberSeats;
            MaximumHorsepower = maximumHorsepower;
            MaximumHorsepowerUnitOfMeasure = maximumHorsepowerUnitOfMeasure;
            MaximumOperatingDistance = maximumOperatingDistance;
            MaximumOutputPower = maximumOutputPower;
            MaximumSpeed = maximumSpeed;
            MaximumSpeedUnitOfMeasure = maximumSpeedUnitOfMeasure;
            Model = model;
            ModelName = modelName;
            ModelYearRange = modelYearRange;
            NumberOfDoors = numberOfDoors;
            PaymentSchedule = paymentSchedule;
            SeatMaterial = seatMaterial;
            SpecialFeatures = specialFeatures;
            StorageVolume = storageVolume;
            StorageVolumeUnitOfMeasure = storageVolumeUnitOfMeasure;
            TireType = tireType;
            TransmissionType = transmissionType;
            Wheels = wheels;
            WheelMaterial = wheelMaterial;
            WheelBase = wheelBase;
            WheelBaseUnitOfMeasure = wheelBaseUnitOfMeasure;
            Year = year;
            PartNumber = partNumber;
            ProductTaxCode = productTaxCode;
            EuEnergyLabelEfficiencyClass = euEnergyLabelEfficiencyClass;
            CustomAttributes = customAttributes;
            Options = options;
            CylinderCount = cylinderCount;
            TorqueValue = torqueValue;
            TorqueUnit = torqueUnit;
            MaxTorqueRpm = maxTorqueRpm;
            GearCount = gearCount;
            GrossCombinationMass = grossCombinationMass;
            GrossVehicleMass = grossVehicleMass;
            ServiceHistory = serviceHistory;
            BatteryInformation = batteryInformation;
            ConditionMaintenanceInfo = conditionMaintenanceInfo;
            TaxHorsepower = taxHorsepower;
            TaxHorsepowerUnitOfMeasure = taxHorsepowerUnitOfMeasure;
        }     

        /// <summary>
        /// 
        /// </summary>		
        public VehicleSKUCommand VehicleSKU { get; internal set; }

        /// <summary>
        /// Value in second for the vehicle to go from 0 to 100km/h (or 0 to 60 mph)
        /// </summary>               
        public double? Acceleration { get; internal set; }

        /// <summary>
        /// Acceleration Unit of the vehicle. E.g:, "0_to_100_kmh"
        /// </summary>                
        public string AccelerationUnitOfMeasure { get; internal set; }

        /// <summary>
        /// Information about the category of the Bike from body list. Will help narrowing search and comparative function
        /// </summary>                
        public string BodyStyle { get; internal set; }

        /// <summary>
        /// The name of the manufacturer from a brand list
        /// </summary>		        
        public string Brand { get; internal set; }

        /// <summary>
        /// Bullet Points 
        /// </summary>                
        public string[] BulletPoints { get; internal set; }

        /// <summary>
        /// Manufacturer color Name
        /// </summary>                
        public string ColorName { get; internal set; }

        /// <summary>
        /// Select the most dominant colour of the product
        /// </summary>                        
        public string ColorMap { get; internal set; }

        /// <summary>
        /// A composite information of the trim and the line.
        /// </summary>                
        public string Configuration { get; internal set; }

        /// <summary>
        /// NEDC value (to be replaced by WLTP). Rejected amount of CO2 per km in grammes
        /// </summary>                
        public float? CO2Emission { get; internal set; }

        /// <summary>
        /// CO2 Emission Unit Of Measure
        /// </summary>        
        public string CO2EmissionUnitOfMeasure { get; internal set; }

        /// <summary>
        /// Brand specific drive system
        /// **note: old name DriveSystemoorCount
        /// </summary>                
        public string DriveSystem { get; internal set; }

        /// <summary>
        /// Definition : The swept volume of pistons inside the cylinders. Given in L (liter), CC (cubic centimeter) or CI (cubic inch). Provided by manufacturer and offen use in the model name.
        /// </summary>                
        public decimal? EngineDisplacement { get; internal set; }

        /// <summary>
        /// Indicate the unit of measure for the item. If EngineDisplacement is populated, you must populate EngineDisplacementUnitOfMeasure.
        /// </summary>                
        public string EngineDisplacementUnitOfMeasure { get; internal set; }

        /// <summary>
        /// The name of the engine from the manufacturer
        /// </summary>                
        public string EngineType { get; internal set; }

        /// <summary>
        /// Provide an environmental description relevant to the product
        /// </summary>          
        public string EnvironmentalDescription { get; internal set; }

        /// <summary>
        /// Fuel tank capacity (L)        
        /// </summary>                      
        public decimal? FuelCapacity { get; internal set; }

        /// <summary>
        /// Fuel Capacity Unit Of Measure. E.g.: cubic_centimeters, liter
        /// </summary>                 
        public string FuelCapacityUnitOfMeasure { get; internal set; }

        /// <summary>
        /// Engine consumption in city. Given in L/100km (liter per 100km) or MPG (Miles per gallon)
        /// </summary>           
        public decimal? FuelEconomyCity { get; internal set; }

        /// <summary>
        /// Fuel Economy City Unit Of Measure. E.g.: miles
        /// </summary>              
        public string FuelEconomyCityUnitOfMeasure { get; internal set; }

        /// <summary>
        /// Engine consumption in higway. Given in L/100km (liter per 100km) or MPG (Miles per gallon)
        /// </summary>          
        public decimal? FuelEconomyHighway { get; internal set; }

        /// <summary>
        /// Fuel Economy Highway Unit Of Measure. E.g.: miles
        /// </summary>                     
        public string FuelEconomyHighwayUnitOfMeasure { get; internal set; }

        /// <summary>
        /// Engine consumption in all road. Also called mixed. Given in L/100km (liter per 100km) or MPG (Miles per gallon)
        /// </summary>                
        public decimal? FuelEconomyCombined { get; internal set; }

        /// <summary>
        /// Fuel Economy Combined Unit Of Measure. E.g.: miles
        /// </summary>                
        public string FuelEconomyCombinedUnitOfMeasure { get; internal set; }

        /// <summary>
        /// Fuel used by the engine from a standard list. Petrol are the most common for bike
        /// </summary>                
        public string FuelType { get; internal set; }

        /// <summary>
        /// Search terms that describe your product: no repetition, no competitor brand names or ASINs
        /// </summary>        
        public string[] GenericKeywords { get; internal set; }

        /// <summary>
        /// Comma separated list of included features
        /// </summary>                
        public string IncludedFeature { get; internal set; }

        /// <summary>
        /// What conditions would indicate that this product should be used
        /// </summary>        
        public string Indications { get; internal set; }

        /// <summary>
        /// Country specific insurance group information
        /// </summary>                
        public string InsuranceGroup { get; internal set; }

        /// <summary>
        /// Color mapped to the dominant colour of the interiors (seats of a car)
        /// </summary>        
        public string InteriorColor { get; internal set; }

        /// <summary>
        /// OEM provided internal (seats) colour name.
        /// </summary>        
        public string InteriorColorName { get; internal set; }

        /// <summary>
        /// Unit of measure used to describe the item display dimensions
        /// </summary>        
        public string ItemDimensionsUnitOfMeasure { get; internal set; }

        /// <summary>
        /// The unit of measure used to describe the weight of the product
        /// </summary>                        
        public string ItemWeightUnitOfMeasure { get; internal set; }

        /// <summary>
        /// Height of vehicle (mm)
        /// </summary>                        
        public decimal? ItemHeight { get; internal set; }

        /// <summary>
        /// Length of vehicle (mm)
        /// </summary>        
        public decimal? ItemLength { get; internal set; }

        /// <summary>
        /// Width of vehicle (mm)
        /// </summary>                        
        public decimal? ItemWidth { get; internal set; }

        /// <summary>
        /// Weight of the Car/Bike. Include one average driver most of the time (75kg) and a fixed amount of fuel to ease comparative capacity. Given in kg
        /// </summary>                
        public decimal? ItemWeight { get; internal set; }

        /// <summary>
        /// Number of seats on the Car/bike
        /// </summary>                
        public int? MaximumCompatibleNumberSeats { get; internal set; }

        /// <summary>
        /// Car/Bike horsepower in hp
        /// </summary>                
        public decimal? MaximumHorsepower { get; internal set; }

        /// <summary>
        /// MaximumHorsepower unit of measure
        /// </summary>
        public string MaximumHorsepowerUnitOfMeasure { get; internal set; }

        /// <summary>
        /// Range per full charge only for hybrid/electric (km)
        /// </summary>        
        public decimal? MaximumOperatingDistance { get; internal set; }

        /// <summary>
        /// Output (kW)
        /// </summary>                        
        public string MaximumOutputPower { get; internal set; }

        /// <summary>
        ///  Maximum speed possible for the Bike specifications. In km/h or mph
        /// </summary>                        
        public decimal? MaximumSpeed { get; internal set; }

        /// <summary>
        /// Maximum speed (in MPH)
        /// </summary>
        public string MaximumSpeedUnitOfMeasure { get; internal set; }

        /// <summary>
        /// Specify the sub-model name of the product as defined by the manufacturer or brand excluding item type, colour, brand or size      
        /// </summary>                
        public string Model { get; internal set; }

        /// <summary>
        /// Specify the model name of the product as defined by the manufacturer or brand excluding item type, colour, brand or size.        
        /// </summary>        
        public string ModelName { get; internal set; }

        /// <summary>
        /// Provide the range of years covered by the product
        /// </summary>                        
        public string ModelYearRange { get; internal set; }

        /// <summary>
        /// Amount of door used for classification
        /// </summary>		                      
        public int? NumberOfDoors { get; internal set; }

        /// <summary>
        /// TBD
        /// </summary>        
        public string PaymentSchedule { get; internal set; }

        /// <summary>
        /// Material of the seat related to the configuraiton of the car and model.
        /// </summary>                
        public string SeatMaterial { get; internal set; }

        /// <summary>
        /// Comma separated list of special features
        /// </summary>        
		public string SpecialFeatures { get; internal set; }

        /// <summary>
		/// Available volume of the car for storage in liter
        /// Ex. value: 300 litres
		/// </summary>		        
        public decimal? StorageVolume { get; internal set; }

        /// <summary>
        /// Unit of measure for the capacity of the product in litres.
        /// </summary>
        public string StorageVolumeUnitOfMeasure { get; internal set; }

        /// <summary>
        /// Full tyre description 
        /// </summary>        
        public string TireType { get; internal set; }

        /// <summary>
        /// Transmission of the vehicle. Offen specific to manufacturer but need to contain at least manual or automatic information.
        /// </summary>		        
        public string TransmissionType { get; internal set; }

        /// <summary>
        /// Type of the wheels with size most of the time. It will be a part of the extended description.
        /// </summary>                
        public string Wheels { get; internal set; }

        /// <summary>
        /// Material and description of the rims/wheels        
        /// </summary>
        public string WheelMaterial { get; internal set; }

        /// <summary>
        /// The distance between the centers of the front and rear wheels. 
        /// For bicycle frames, the distance between the front wheel dropout and rear wheel dropout
        /// </summary>
        public decimal? WheelBase { get; internal set; }

        /// <summary>
        /// Wheelbase unit of measure. E.g.: MM
        /// </summary>
        public string WheelBaseUnitOfMeasure { get; internal set; }

        /// <summary>      
        /// Year of manufacture for new vehicle, 
        /// Year of First registration for used vehicle
        /// </summary>                        
        public int? Year { get; internal set; }

        /// <summary>
        /// If applicable, please submit the manufacturer's part number for the product.  
        /// For most products, this will be identical to the model number; however, some manufacturers distinguish part number from model number.
        /// </summary>
        public string PartNumber { get; internal set; }

        /// <summary>        
        /// Amazon standard code to identify the tax properties of a product.
        /// </summary>
        public string ProductTaxCode { get; internal set; }

        /// <summary>
        /// Energy efficiency class
        /// </summary>
        public string EuEnergyLabelEfficiencyClass { get; internal set; }

        /// <summary>
        /// List of custom attributes
        /// </summary>        
        public List<CustomAttributeCommand> CustomAttributes { get; internal set; }

        /// <summary>
        /// Options - for the carmarketshop
        /// </summary>
        public List<dynamic> Options { get; internal set; }

        /// <summary>
        /// The number of cylinder of the vehicle engine.
        /// </summary>
        /// <value>The number of cylinder of the vehicle engine.</value>        
        public int? CylinderCount { get; internal set; }

        /// <summary>
        /// The torque of the vehicle engine.
        /// </summary>
        /// <value>The torque of the vehicle engine.</value>        
        public float? TorqueValue { get; internal set; }

        /// <summary>
        /// Gets or Sets TorqueUnit
        /// </summary>        
        public string TorqueUnit { get; internal set; }

        /// <summary>
        /// The max torque RPM of the vehicle.
        /// </summary>
        /// <value>The max torque RPM of the vehicle.</value>        
        public int? MaxTorqueRpm { get; internal set; }

        /// <summary>
        /// The number of gear of the vehicle.
        /// </summary>
        /// <value>The number of gear of the vehicle.</value>        
        public int? GearCount { get; internal set; }

        /// <summary>
        /// The gross mass of the vehicle and trailer.
        /// </summary>
        /// <value>The gross mass of the vehicle and trailer.</value>        
        public float? GrossCombinationMass { get; internal set; }

        /// <summary>
        /// The gross mass of the vehicle.
        /// </summary>
        /// <value>The gross mass of the vehicle.</value>        
        public float? GrossVehicleMass { get; internal set; }

        /// <summary>
        /// The service history of the vehicle.
        /// </summary>
        /// <value>The service history of the vehicle.</value>        
        public string ServiceHistory { get; internal set; }

        /// <summary>
        /// Battery information
        /// Only for Italy
        /// </summary>        
        public BatteryInformationCommand BatteryInformation { get; internal set; }

        /// <summary>
        /// Condition Maintenance Info       
        /// </summary>        
        public ConditionMaintenanceInfoCommand ConditionMaintenanceInfo { get; internal set; }

        /// <summary>
		/// Tax horsepower
		/// </summary>		
        public decimal? TaxHorsepower { get; internal set; }

        /// <summary>
        /// Tax horsepower unit of measure
        /// </summary>                
        public string TaxHorsepowerUnitOfMeasure { get; internal set; }        
    }
}





[JsonConverter(typeof(StringEnumConverter))]
public enum FieldType
{
    [EnumMember(Value = "body_style")]
    body_style,
    [EnumMember(Value = "torque_unit_of_measure")]
    torque_unit_of_measure,
    [EnumMember(Value = "color_map")]
    color_map,
    [EnumMember(Value = "drive_system")]
    drive_system,
    [EnumMember(Value = "fuel_type")]
    fuel_type,
    [EnumMember(Value = "interior_color_map")]
    interior_color_map,
    [EnumMember(Value = "transmission_type")]
    transmission_type,
    [EnumMember(Value = "acceleration_unit_of_measure")]
    acceleration_unit_of_measure,
    [EnumMember(Value = "currency")]
    currency,
    [EnumMember(Value = "item_dimensions_unit_of_measure")]
    item_dimensions_unit_of_measure,
    [EnumMember(Value = "item_weight_unit_of_measure")]
    item_weight_unit_of_measure,
    [EnumMember(Value = "mileage_unit_of_measure")]
    mileage_unit_of_measure,
    [EnumMember(Value = "co2_emission_unit_of_measure")]
    co2_emission_unit_of_measure,
    [EnumMember(Value = "fuel_capacity_unit_of_measure")]
    fuel_capacity_unit_of_measure,
    [EnumMember(Value = "fuel_economy_city_unit_of_measure")]
    fuel_economy_city_unit_of_measure,
    [EnumMember(Value = "fuel_economy_highway_unit_of_measure")]
    fuel_economy_highway_unit_of_measure,
    [EnumMember(Value = "fuel_economy_combined_unit_of_measure")]
    fuel_economy_combined_unit_of_measure,
    [EnumMember(Value = "engine_displacement_unit_of_measure")]
    engine_displacement_unit_of_measure,
    [EnumMember(Value = "maximum_speed_unit_of_measure")]
    maximum_speed_unit_of_measure,
    [EnumMember(Value = "storage_volume_unit_of_measure")]
    storage_volume_unit_of_measure,
    [EnumMember(Value = "wheelbase_unit_of_measure")]
    wheelbase_unit_of_measure,
    [EnumMember(Value = "eu_energy_label_efficiency_class")]
    eu_energy_label_efficiency_class,
    [EnumMember(Value = "financeMode")]
    financeMode,
    [EnumMember(Value = "offering_condition")]
    offering_condition,
    [EnumMember(Value = "offering_subcondition")]
    offering_subcondition,
    [EnumMember(Value = "year")]
    year,
    [EnumMember(Value = "product_tax_code")]
    product_tax_code,
    [EnumMember(Value = "marketplaceId")]
    marketplaceId,
    [EnumMember(Value = "location")]
    location,
    [EnumMember(Value = "environmentalDescription")]
    environmentalDescription,
    [EnumMember(Value = "o_streetType")]
    o_streetType,
    [EnumMember(Value = "o_occupation")]
    o_occupation,
    [EnumMember(Value = "o_nationality")]
    o_nationality,
    [EnumMember(Value = "o_gender")]
    o_gender,
    [EnumMember(Value = "brand")]
    brand,
    [EnumMember(Value = "warranty_duration_unit_of_measure")]
    warranty_duration_unit_of_measure
}

Y me han pedido que haga estas validaciones:

location
dimension Unit - length - width - height
weight Unit  - weight
co2 Unit, - co2
fuel Economy Unit - fuel economy
fuel combined Unit - fuel combined 
fuel highwayUnit  - fuel highway



por ejemplo, si recibo alguna de las dimensiones del coche (length - width - height) pero no recibo el dimension Unit (ItemDimensionsUnitOfMeasure), sería error
y así con los demás.


Lo que no entiendo es por qué está hecho directamente en el command en vez de en un validador...