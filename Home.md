Vale, lo que hablábamos de las validaciones siguientes:

location
dimension Unit - length - width - height
weight Unit  - weight
co2 Unit, - co2
fuel Economy Unit - fuel economy
fuel combined Unit - fuel combined 
fuel highwayUnit  - fuel highway


Es añadirlo aquí:


using FluentValidation;
using System;
using System.Linq;

namespace Ald.Omega.Dispatcher.Application.Campaigns.CampaignValidation
{
    public class VehicleCommandValidator : AbstractValidator<VehicleCommand>
    {
        protected const string prefix = "I18NItems[0].Car.";

        public VehicleCommandValidator()
        {
            // VehicleSKU Fluent Validator
            RuleFor(p => p.VehicleSKU).SetValidator(new VehicleSKUCommandValidator());

            // Condition maintenance info Fluent Validator
            RuleFor(p => p.ConditionMaintenanceInfo).SetValidator(new ConditionMaintenanceInfoCommandValidator());

            // BatteryInformation Fluent Validator
            RuleFor(p => p.BatteryInformation).SetValidator(new BatteryInformationCommandValidator());            

            // CustomAttributes with no duplicated keys 
            RuleFor(p => p.CustomAttributes)
                .ValidateCustomAttributes();

            // Bullets number from 0 to 5
            RuleFor(p => p.BulletPoints.Count())
                .InclusiveBetween(0, 5)
                .When(p => (p.BulletPoints?.Any() ?? false) && p.IsAmz)
                .WithErrorCode($"{prefix}BulletPoints")
                .WithMessage("Bullet list must have between 0 and 5 points.");

            // All BulletPoints musn´t exced 500 chars.
            RuleForEach(p => p.BulletPoints)
                .MaximumLength(500)
                .When(p => p.IsAmz)
                .WithErrorCode($"{prefix}BulletPoints")
                .WithMessage("Bullet point text must not exceed more than 500 characters.");

            // Checked with a correct number of words and no words repetition        
            RuleFor(p => p.GenericKeywords)
                .ValidateGenericKeywords();

            // Year between 2000 - 9999 range
            RuleFor(p => p.Year)
                .InclusiveBetween(2000, 9999)
                .WithErrorCode($"{prefix}Year")
                .WithMessage("The field 'Year' must be between 2000 and 9999.");

            // IncludedFeature 2000 characters max.
            RuleFor(p => p.IncludedFeature)
                .MaximumLength(2000)
                .When(p => p.IsAmz)
                .WithErrorCode($"{prefix}IncludedFeature")
                .WithMessage("The field 'IncludedFeature' must not exceed 2000 characters.");

            // SpecialFeatures 500 characters max. 
            RuleFor(p => p.SpecialFeatures)
                .MaximumLength(500)
                .When(p => p.IsAmz)
                .WithErrorCode($"{prefix}SpecialFeatures")
                .WithMessage("The field 'SpecialFeatures' must not exceed 500 characters.");

            // **Data annotations validations**

            // Acceleration between 1 and 100
            RuleFor(p => p.Acceleration)
                .InclusiveBetween(1, 100)
                .WithErrorCode($"{prefix}Acceleration")
                .When(p => p.IsAmz)
                .WithMessage("The field 'Acceleration' must be between 1 and 100.");

            // BodyStyle required
            RuleFor(p => p.BodyStyle)
                .NotEmpty()
                .WithErrorCode($"{prefix}BodyStyle")
                .WithMessage("The 'BodyStyle' field is required.");

            // Brand length cannot be greater than 50 chars
            RuleFor(p => p.Brand.Length)
                .LessThanOrEqualTo(50)
                .When(p => !string.IsNullOrEmpty(p.Brand))
                .WithErrorCode($"{prefix}Brand")
                .WithMessage("The 'Brand' cannot be greater than 50 chararcters.");

            // Brand required
            RuleFor(p => p.Brand)
                .NotEmpty()
                .WithErrorCode($"{prefix}Brand")
                .WithMessage("The 'Brand' field is required.");

            // ColorName required
            RuleFor(p => p.ColorName)
                .NotEmpty()
                .WithErrorCode($"{prefix}ColorName")
                .WithMessage("The 'ColorName' field is required.");

            // ColorMap required
            RuleFor(p => p.ColorMap)
                .NotEmpty()
                .WithErrorCode($"{prefix}ColorMap")
                .WithMessage("The 'ColorMap' field is required.");

            // Configuration required
            RuleFor(p => p.Configuration)
                .NotEmpty()
                .WithErrorCode($"{prefix}Configuration")
                .WithMessage("The 'Configuration' field is required.");

            // CO2Emission between 0 and 1000
            RuleFor(p => p.CO2Emission)                
                .InclusiveBetween(0, 1000)
                .WithErrorCode($"{prefix}CO2Emission")
                .WithMessage("The 'CO2Emission' value between 0 and 1000.");

            // DriveSystem required
            RuleFor(p => p.DriveSystem)
                .NotEmpty()
                .WithErrorCode($"{prefix}DriveSystem")
                .WithMessage("The 'DriveSystem' field is required.");

            // EngineDisplacement required
            RuleFor(p => p.EngineDisplacement)
                .NotNull()
                .WithErrorCode($"{prefix}EngineDisplacement")
                .WithMessage("The 'EngineDisplacement' field is required.");

            // EngineDisplacementUnitOfMeasure required
            RuleFor(p => p.EngineDisplacementUnitOfMeasure)
                .NotEmpty()
                .WithErrorCode($"{prefix}EngineDisplacementUnitOfMeasure")
                .WithMessage("The 'EngineDisplacementUnitOfMeasure' field is required.");

            // EngineType required
            RuleFor(p => p.EngineType)
                .NotEmpty()
                .WithErrorCode($"{prefix}EngineType")
                .WithMessage("The 'EngineType' field is required.");

            // EngineType length cannot be greater than 50 chars
            RuleFor(p => p.EngineType.Length)
                .LessThanOrEqualTo(50)
                .When(p => !string.IsNullOrEmpty(p.EngineType))
                .WithErrorCode($"{prefix}EngineType")
                .WithMessage("The 'EngineType' cannot be greater than 50 chararcters.");

            // FuelCapacity value between 0 and 1000
            RuleFor(p => p.FuelCapacity)
                .InclusiveBetween(0, 1000)
                .WithErrorCode($"{prefix}FuelCapacity")
                .WithMessage("'FuelCapacity' value between 0 and 1000.");

            // FuelEconomyCity value between 0 and 100
            RuleFor(p => p.FuelEconomyCity)
                .InclusiveBetween(0, 100)
                .WithErrorCode($"{prefix}FuelEconomyCity")
                .WithMessage("'FuelEconomyCity' value between 0 and 100.");

            // FuelEconomyCity decimal value with a maximum of 1 decimal digit required
            RuleFor(p => p.FuelEconomyCity)
                .PrecisionScale(4, 1, true)
                .WithErrorCode($"{prefix}FuelEconomyCity")
                .WithMessage("Decimal value with a maximum of 1 decimal digit required.");

            // FuelEconomyHighway value between 0 and 100
            RuleFor(p => p.FuelEconomyHighway)
                .InclusiveBetween(0, 100)
                .WithErrorCode($"{prefix}FuelEconomyHighway")
                .WithMessage("'FuelEconomyHighway' value between 0 and 100.");

            // FuelEconomyHighway decimal value with a maximum of 1 decimal digit required
            RuleFor(p => p.FuelEconomyHighway)
                .PrecisionScale(4, 1, true)
                .WithErrorCode($"{prefix}FuelEconomyHighway")
                .WithMessage("Decimal value with a maximum of 1 decimal digit required.");

            // FuelEconomyCombined value between 0 and 100
            RuleFor(p => p.FuelEconomyCombined)
                .InclusiveBetween(0, 100)
                .WithErrorCode($"{prefix}FuelEconomyCombined")
                .WithMessage("'FuelEconomyCombined' value between 0 and 100.");

            // FuelEconomyCombined decimal value with a maximum of 1 decimal digit required
            RuleFor(p => p.FuelEconomyCombined)
                .PrecisionScale(4, 1, true)
                .WithErrorCode($"{prefix}FuelEconomyCombined")
                .WithMessage("Decimal value with a maximum of 1 decimal digit required.");

            // FuelType required
            RuleFor(p => p.FuelType)
                .NotEmpty()
                .WithErrorCode($"{prefix}FuelType")
                .WithMessage("The 'FuelType' field is required.");

            // InteriorColor required
            RuleFor(p => p.InteriorColor)
                .NotEmpty()
                .WithErrorCode($"{prefix}InteriorColor")
                .WithMessage("The 'InteriorColor' field is required.");

            // InteriorColorName required
            RuleFor(p => p.InteriorColorName)
                .NotEmpty()
                .WithErrorCode($"{prefix}InteriorColorName")
                .WithMessage("The 'InteriorColorName' field is required.");

            // ItemWeight value between 1 and int MaxValue
            RuleFor(p => p.ItemWeight)
                .InclusiveBetween(1, int.MaxValue)
                .WithErrorCode($"{prefix}ItemWeight")
                .When(p => p.IsAmz)
                .WithMessage($"The ItemWeight field must be between 1 and {int.MaxValue}.");

            // MaximumCompatibleNumberSeats value between 1 and 20
            RuleFor(p => p.MaximumCompatibleNumberSeats)
                .InclusiveBetween(1, 20)
                .WithErrorCode($"{prefix}MaximumCompatibleNumberSeats")
                .When(p => p.IsAmz)
                .WithMessage("The 'MaximumCompatibleNumberSeats' field must be between 1 and 20.");

            // MaximumHorsepower required
            RuleFor(p => p.MaximumHorsepower)
                .NotNull()
                .WithErrorCode($"{prefix}MaximumHorsepower")
                .WithMessage("The 'MaximumHorsepower' field is required.");

            // MaximumHorsepower value between 1 and 10000
            RuleFor(p => p.MaximumHorsepower)
                .InclusiveBetween(1, 10000)
                .WithErrorCode($"{prefix}MaximumHorsepower")
                .When(p => p.IsAmz)
                .WithMessage("The 'MaximumHorsepower' field must be between 1 and 10000.");
            
            // MaximumHorsepower required
            RuleFor(p => p.MaximumHorsepowerUnitOfMeasure)
                .NotEmpty()
                .WithErrorCode($"{prefix}MaximumHorsepowerUnitOfMeasure")
                .WithMessage("The 'MaximumHorsepowerUnitOfMeasure' field is required.");


            // MaximumOutputPower required
            RuleFor(p => p.MaximumOutputPower)
                .NotEmpty()
                .WithErrorCode($"{prefix}MaximumOutputPower")
                .WithMessage("The 'MaximumOutputPower' field is required.");

            // MaximumSpeed value between 1 and 1000
            RuleFor(p => p.MaximumSpeed)
                .InclusiveBetween(1, 1000)
                .WithErrorCode($"{prefix}MaximumSpeed")
                .When(p => p.IsAmz)
                .WithMessage("The 'MaximumSpeed' field must be between 1 and 1000.");

            // ModelName required
            RuleFor(p => p.ModelName)
                .NotEmpty()
                .WithErrorCode($"{prefix}ModelName")
                .WithMessage("The 'ModelName' field is required.");

            // ModelYearRange required
            RuleFor(p => p.ModelYearRange)
                .NotEmpty()
                .WithErrorCode($"{prefix}ModelYearRange")
                .WithMessage("The 'ModelYearRange' field is required.");

            // NumberOfDoors value between 1 and 10
            RuleFor(p => p.NumberOfDoors)
                .NotNull()
                .InclusiveBetween(1, 10)
                .WithErrorCode($"{prefix}NumberOfDoors")
                .When(p => p.IsAmz)
                .WithMessage("The 'NumberOfDoors' field must be between 1 and 10.");

            // StorageVolume value between 0.01 and 2500.00
            RuleFor(p => p.StorageVolume)
                .InclusiveBetween(0.01m, 2500.00m)
                .WithErrorCode($"{prefix}StorageVolume")
                .WithMessage("The 'StorageVolume' field must be between 0.01 and 2500.00.");

            // TransmissionType required
            RuleFor(p => p.TransmissionType)
                .NotEmpty()
                .WithErrorCode($"{prefix}TransmissionType")
                .WithMessage("The 'TransmissionType' field is required.");

            // Year required
            RuleFor(p => p.Year)
                .NotNull()
                .WithErrorCode($"{prefix}Year")
                .WithMessage("The 'Year' field is required.");
            
        }       
    }
}
