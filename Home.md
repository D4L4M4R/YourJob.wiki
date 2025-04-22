Aquí se están comprobando unas restricciones genéricas que se traen de BD. Estas restricciones se obtienen por Marketplace y cada una tiene el MarketplaceId al que pertenece, el código de la restricción y un campo Required para saber si es requerida.
Están en una tabla en BD porque podría crecer y así será más fácil de mantener.
Únicamente es ampliar un enum que hay en Angular, con las nuevas restricciones que se añadan.
Por eso mi compañero Javier ha añadido la clase RestrictionCommandValidator a las validaciones de MetadataCommandValidator.


using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
using FluentValidation;
using Microsoft.EntityFrameworkCore.Metadata.Internal;
using Omega.Business.Base.Enums;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;

namespace Ald.Omega.Dispatcher.Application.Campaigns.CampaignValidation
{
    public class MetadataCommandValidator : AbstractValidator<MetadataCommand>
    {
        protected const string prefix = "I18NItems[0].";

        public MetadataCommandValidator(IMarketplaceDelegationRepository marketplaceDelegationRepository)
        {
            // Vehicle Fluent Validator
            RuleFor(p => p.Vehicle).SetValidator(new VehicleCommandValidator());
            // Restrictions Fluent Validator
            RuleFor(p => p.Restrictions).SetValidator(new RestrictionCommandValidator(marketplaceDelegationRepository)).When(p => !p.IsDraft??false);

            RuleFor(p => new { p.Location, p.CountrySource })
                .Must(p => p.Location != "0")
                .When(p => p.CountrySource == CountryCodeEnum.ES.ToString())
                .WithErrorCode("Location")
                .WithMessage("The 'Location': '{PropertyValue}' is not valid.");
            
            RuleFor(p => p.VehicleType)               
               .Must(p => !(string.IsNullOrWhiteSpace(p)) && (p.Equals("Car") || p.Equals("Bike")))
               .WithErrorCode($"{prefix}Type")
               .WithMessage("With vehicle type car/bike a car/bike information must be included");              

            // If ConditionType is "new", don´t include ConditionNote
            RuleFor(p => p.ConditionNote)
                .Must(p => string.IsNullOrWhiteSpace(p))
                .When(p => p.ConditionType?.Trim().ToLower() != EnumConditionType.Used.ToString().ToLower())
                .WithErrorCode($"{prefix}ConditionNote")
                .WithMessage("'ConditionNote' is not accepted for products with a new condition type.");

            // ConditionType required
            RuleFor(p => p.ConditionType)
                .NotEmpty()
                .WithErrorCode("ConditionType")
                .WithMessage("The 'ConditionType' field is required.");            

            // Currency required
            RuleFor(p => p.Currency)
                .NotEmpty()
                .WithErrorCode("Currency")
                .WithMessage("The 'Currency' field is required.");

            // Vat value between 0 and 1
            RuleFor(p => p.Vat)
                .InclusiveBetween(0, 1)
                .WithErrorCode($"{prefix}Vat")
                .WithMessage("'Vat' value between 0 and 1.");

            // CountrySource  required
            RuleFor(p => p.Vat)
                .NotNull()
                .WithErrorCode("Vat")
                .WithMessage("The 'Vat' field is required.");

            // FirstRegistrationDate: validate correct format (not required value)
            RuleFor(p => p.FirstRegistrationDate)
                .Must(p => FactoryValidatorBase.ValidateDate(p))
                .When(p => !string.IsNullOrEmpty(p.FirstRegistrationDate))
                .WithErrorCode("FirstRegistrationDate")
                .WithMessage("The field 'FirstRegistrationDate' must be between 1/1/2000 12:00:00 AM and 12/31/2500 12:00:00 AM.");

            // Mileage value between 0 and int maxValue
            RuleFor(p => p.Mileage)
                .InclusiveBetween(0, int.MaxValue)
                .When(p => p.Mileage.HasValue)
                .WithErrorCode("Mileage")
                .WithMessage($"The 'Mileage' field must be between 0 and {int.MaxValue}.");            

            // PreviousOwnerCount value between 0 and int maxValue (not required value)
            RuleFor(p => p.PreviousOwnerCount)
                .InclusiveBetween(0, int.MaxValue)
                .When(p => p.PreviousOwnerCount != null)
                .WithErrorCode("PreviousOwnerCount")
                .WithMessage($"The field 'PreviousOwnerCount' must be between 0 and {int.MaxValue}.");

            // If ConditionType is Used, SubconditionType is required            
            RuleFor(p => p.SubconditionType)
                .Must(p => !(string.IsNullOrEmpty(p)))
                .When(p => p.ConditionType?.Trim().ToLower() == EnumConditionType.Used.ToString().ToLower())
                .WithErrorCode("SubconditionType")
                .WithMessage("'SubconditionType' is required when ConditionType is Used.");

            // If ConditionType is New, SubconditionType only could be new
            RuleFor(p => p.SubconditionType)
                .Must(p => string.IsNullOrEmpty(p) || p.Trim().ToLower() == EnumConditionType.New.ToString().ToLower())
                .When(p => p.ConditionType?.Trim().ToLower() == EnumConditionType.New.ToString().ToLower())
                .WithErrorCode("SubconditionType")
                .WithMessage("'SubconditionType' cannot be '{PropertyValue}'.");

            // **Data annotations validations**

            // Locale required
            RuleFor(p => p.Locale)
                .NotEmpty()
                .WithErrorCode($"{prefix}Locale")
                .WithMessage("The 'Locale' field is required.");

            // ConditionNote MaxLength(2000)
            RuleFor(p => p.ConditionNote)
               .MaximumLength(2000)
               .When(p => !string.IsNullOrEmpty(p.ConditionNote))
               .WithErrorCode($"{prefix}ConditionNote")
               .WithMessage("The 'ConditionNote' field must not exceed 2000 characters.");

            // LegalNotice MaxLength(2500)
            RuleFor(p => p.LegalNotice)
               .MaximumLength(2500)
               .When(p => !string.IsNullOrEmpty(p.LegalNotice))
               .WithErrorCode($"{prefix}LegalNotice")
               .WithMessage("The 'LegalNotice' field must not exceed 2500 characters.");

            // Description required
            RuleFor(p => p.Description)
                .NotEmpty()
                .WithErrorCode($"{prefix}Description")
                .WithMessage("The 'Description' field is required.");

            // Description MaxLength(2500)
            RuleFor(p => p.Description)
               .MaximumLength(2500)
               .When(p => !string.IsNullOrEmpty(p.Description) && p.Vehicle.IsAmz)
               .WithErrorCode($"{prefix}Description")
               .WithMessage("The 'Description' field must not exceed 2500 characters.");

            // Title required
            RuleFor(p => p.Title)
                .NotEmpty()
                .WithErrorCode($"{prefix}Title")
                .WithMessage("The 'Title' field is required.");

            // Title MaxLength(200)
            RuleFor(p => p.Title)
               .MaximumLength(200)
               .When(p => !string.IsNullOrEmpty(p.Title))
               .WithErrorCode($"{prefix}Title")
               .WithMessage("The 'Title' field must not exceed 200 characters.");

            //RuleFor(x => x).Custom(ValidateRequiredFields);
        }
        public class RestrictionCommandValidator : AbstractValidator<MetadataCommand.RestrictionCommand>
        {
            protected const string prefix = "I18NItems[0].Car.";
            private readonly IMarketplaceDelegationRepository _marketplaceDelegationRepository;

            public RestrictionCommandValidator(IMarketplaceDelegationRepository marketplaceDelegationRepository)
            {
                _marketplaceDelegationRepository = marketplaceDelegationRepository;

                RuleFor(p => p).Custom(ValidateRequiredFields);
            }
            private void ValidateRequiredFields(MetadataCommand.RestrictionCommand command, ValidationContext<MetadataCommand.RestrictionCommand> context)
            {
                var requiredFields = _marketplaceDelegationRepository.GetMarketplaceRestrictions(command.Marketplaces, command.Owner);

                foreach(var requiredFieldsByMk in requiredFields)
                {
                    var requiredButNull = command.RestrictionsToCheck.Keys.Where(x => requiredFieldsByMk.Value.Select(x => x.Name).ToList().Contains(x.ToString()) && command.RestrictionsToCheck[x] == null);
                    if (requiredButNull?.Any()??false)
                    {
                        foreach(var requiredField in requiredButNull)
                        {
                            context.AddFailure(new FluentValidation.Results.ValidationFailure(
                                $"{prefix}{requiredField.ToString()}",
                                $"{requiredField.ToString()} is required for marketplace {requiredFieldsByMk.Key}")
                            {
                                ErrorCode = $"{prefix}{requiredField.ToString()}"
                            });
                        }
                    }
                }
            }
        }        
    }
}


Lo que me dice mi jefe con respecto a la propiedad location es lo siguiente:

En las validaciones, miras que si el locations está como obligatorio en las restricciones, miras si el location de la campaña está vacío, entonces el validador devuelve el error.

¿Cómo miro el location de la campaña? No tengo ni idea. Entiendo que será el valor location que hay en MetadataCommand. Pero cómo compruebo esto:

RuleFor(p=> p.Location)
    .NotEmpty()

Y que además, location exista y esté como Required en las restricciones devueltas por:

_marketplaceDelegationRepository.GetMarketplaceRestrictions(command.Marketplaces, command.Owner);