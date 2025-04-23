Quiero testear este validator:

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

            foreach (var requiredFieldsByMk in requiredFields)
            {
                var requiredButNull = command.RestrictionsToCheck.Keys.Where(x => requiredFieldsByMk.Value.Select(x => x.Name).ToList().Contains(x.ToString()) && command.RestrictionsToCheck[x] == null);
                if (requiredButNull?.Any() ?? false)
                {
                    foreach (var requiredField in requiredButNull)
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

Este es el command:

using Ald.Omega.Dispatcher.Domain.Enums;
using Ald.Omega.Dispatcher.Domain.Views;
using DocumentFormat.OpenXml.Drawing;
using PartnerCommunicator.Abstractions.Enums;
using System.Collections.Generic;

namespace Ald.Omega.Dispatcher.Application.Campaigns
{
    /// <summary>
    /// Campaign and I18NItems fields used in both creation and modification
    /// </summary>
    public class MetadataCommand
    {
        public class RestrictionCommand
        {

            public RestrictionCommand(List<string> marketplaces, Dictionary<FieldTypeRestrictionValuesEnum, string> restrictionsToCheck, string owner)
            {
                this.Marketplaces = marketplaces;
                this.RestrictionsToCheck = restrictionsToCheck;
                this.Owner = owner;
            }

            public List<string> Marketplaces { get; }
            public Dictionary<FieldTypeRestrictionValuesEnum, string> RestrictionsToCheck { get; }
            public string Owner { get; }
        }
        /// <summary>
        /// Parametless constructor
        /// </summary>
        public MetadataCommand() { }
        /// <summary>
        /// Constructor
        /// </summary>
        /// <param name="partnerBrand"></param>
        /// <param name="partnerLogo"></param>
        /// <param name="currency"></param>
        /// <param name="vat"></param>
        /// <param name="firstRegistrationDate"></param>
        /// <param name="mileage"></param>
        /// <param name="mileageUnitOfMeasure"></param>
        /// <param name="previousOwnerCount"></param>
        /// <param name="yearFirstRegistration"></param>
        /// <param name="conditionType"></param>
        /// <param name="subconditionType"></param>
        /// <param name="category"></param>
        /// <param name="warrantyDuration"></param>
        /// <param name="warrantyDurationUnitOfMeasure"></param>
        /// <param name="location"></param>
        /// <param name="vehicle"></param>        
        /// <param name="multimediaFunctionality"></param>
        /// <param name="locale"></param>
        /// <param name="services"></param>
        /// <param name="legalNotice"></param>
        /// <param name="description"></param>
        /// <param name="title"></param>
        /// <param name="conditionNote"></param>
        /// <param name="financialInfo"></param>
        /// <param name="vehicleType"></param>
        /// <param name="countrySource"></param>
        public MetadataCommand(string partnerBrand,
                               string partnerLogo,
                               string currency,
                               double? vat,
                               string firstRegistrationDate,
                               int? mileage,
                               string mileageUnitOfMeasure,
                               int? previousOwnerCount,
                               string yearFirstRegistration,
                               string conditionType,
                               string subconditionType,
                               string category,
                               int? warrantyDuration,
                               string warrantyDurationUnitOfMeasure,
                               string location,
                               VehicleCommand vehicle,                               
                               string multimediaFunctionality,
                               string locale,
                               string[] services,
                               string legalNotice,
                               string description,
                               string title,
                               string conditionNote,
                               FinancialInfoCommand financialInfo,
                               string vehicleType,
                               string countrySource,
                               bool? isDraft,
                               string owner)
        {
            PartnerBrand = partnerBrand;
            PartnerLogo = partnerLogo;
            Currency = currency;
            Vat = vat;
            FirstRegistrationDate = firstRegistrationDate;
            Mileage = mileage;
            MileageUnitOfMeasure = mileageUnitOfMeasure;
            PreviousOwnerCount = previousOwnerCount;
            YearFirstRegistration = yearFirstRegistration;
            ConditionType = conditionType;
            SubconditionType = subconditionType;
            Category = category;
            WarrantyDuration = warrantyDuration;
            WarrantyDurationUnitOfMeasure = warrantyDurationUnitOfMeasure;
            Location = location;
            Vehicle = vehicle ?? throw new System.ArgumentNullException(nameof(vehicle));            
            MultimediaFunctionality = multimediaFunctionality;
            Locale = locale;
            Services = services;
            LegalNotice = legalNotice;
            Description = description;
            Title = title;
            ConditionNote = conditionNote;
            FinancialInfo = financialInfo;
            VehicleType = vehicleType;
            CountrySource = countrySource;
            this.Restrictions = new RestrictionCommand(Vehicle.AllMarketplaces, Utils.GetEnumPropertyValues(vehicle), owner);
            IsDraft = isDraft;
            Owner = owner;
        }

        /// <summary>
        /// Whitelabelling - In case the campaign has to be whitelabeled, the name of the partner
        /// </summary>
        public string PartnerBrand { get; internal set; }

        /// <summary>
        /// Whitelabelling - In case the campaign has to be whitelabeled, the URL for a logo of the partner
        /// </summary>
        public string PartnerLogo { get; internal set; }

        /// <summary>
        /// Currency of the offer
        /// </summary>        
        public string Currency { get; internal set; }

        /// <summary>
        /// % of the VAT applied. Must be a value between 0 and 1
        /// </summary>        
        public double? Vat { get; internal set; }

        /// <summary>
        /// Last day the campaign must be active. No required if there is no end date
        /// </summary>        
        public string FirstRegistrationDate { get; internal set; }

        /// <summary>
        /// Mileage of the offer in km or miles. Can be 0 if new
        /// </summary>        
        public int? Mileage { get; internal set; }

        /// <summary>
        /// Odometer Unit - km or miles.
        /// </summary>        
        public string MileageUnitOfMeasure { get; internal set; }

        /// <summary>
        /// Used cars. Number of previous owner when used car. 
        /// Information grabbed from car history using VIN number
        /// </summary>        
        public int? PreviousOwnerCount { get; internal set; }

        /// <summary>
        /// Used/Stock cars. Registration date provided by car history using VIN number. Can be country specific
        /// </summary>
        public string YearFirstRegistration { get; internal set; }

        /// <summary>
        /// The condition of the item when used. From an Amazon given list. 
        /// Select from the list of valid values: New, Used or Refurbished        
        /// </summary>                 
        public string ConditionType { get; internal set; }

        /// <summary>
        /// Subcondition of vehicle.
        /// Select from the list of valid values: New, Like New, Very Good, Good, Acceptable, Refurbished
        /// </summary>
        public string SubconditionType { get; internal set; }

        /// <summary>
        /// Category of the cars included into the campaign
        /// </summary>
        public string Category { get; internal set; }

        /// <summary>
		/// Warranty duration in month or year
		/// </summary>		        
        public int? WarrantyDuration { get; internal set; }

        /// <summary>
        /// Warranty Duration Unit Of Measure - month, year
        /// </summary>        
        public string WarrantyDurationUnitOfMeasure { get; internal set; }
        
        /// <summary>
        /// The location code where the vehicle is.
        /// </summary>
        /// <value>The location code where the vehicle is.</value>
        public string Location { get; internal set; }
        
        /// <summary>
        /// Vehicle data
        /// </summary>
        public VehicleCommand Vehicle { get; internal set; }
        
        /// <summary>
        /// Multimedia system onboard
        /// </summary>		   
        public string MultimediaFunctionality { get; internal set; }       

        /// <summary>
        ///  Language code in ISO 639-1 
        ///  Represented by the Microsoft Windows Language Code Identifier LCID to represent country and language.
        /// </summary>                
        public string Locale { get; internal set; }

        /// <summary>
        /// Item description. Array of services included in the campaign
        /// </summary>        
        public string[] Services { get; internal set; }

        /// <summary>
        /// Any legal text that has to be shown in the marketplace item description
        /// 2.5000 chars maximun length
        /// </summary>        
        public string LegalNotice { get; internal set; }

        /// <summary>
        /// Description of the campaign
        /// </summary>		                
        public string Description { get; internal set; }

        /// <summary>
        /// Title of the campaign
        /// </summary>		        
        public string Title { get; internal set; }

        /// <summary>
        /// Descriptive text explaining the item’s condition
        /// </summary>        
        public string ConditionNote { get; internal set; }

        /// <summary>
        /// Financial information
        /// </summary>        
        public FinancialInfoCommand FinancialInfo { get; internal set; }

        /// <summary>
        /// Vehicle type: Car/Bike
        /// </summary>        
        public string VehicleType { get; internal set; }

        /// <summary>
        /// Country Source
        /// </summary>        
        public string CountrySource { get; internal set; }
        public RestrictionCommand Restrictions { get; private set; }
        public bool? IsDraft { get; internal set; }
        public string Owner { get; internal set; }
    }
}


Esto es lo que llevo:

using Ald.Omega.Dispatcher.Application.Campaigns.CampaignValidation;
using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
using FluentAssertions;
using FluentValidation.TestHelper;
using Moq;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using System.Threading.Tasks;
using Xunit;
using static Ald.Omega.Dispatcher.Application.Campaigns.MetadataCommand;

namespace Ald.Omega.Dispatcher.Application.Tests.CommandValidators
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class RestrictionCommandValidatorTest_L0
    {
        private const string _defaultOwner = "ES";
        private static List<string> _defaultLocales = new List<string>() { "ES" };

        private RestrictionCommandValidator _restrictionCommandValidator;
        private Mock<IMarketplaceDelegationRepository> _mkDelegationRepository;


        public RestrictionCommandValidatorTest_L0()
        {
            _mkDelegationRepository = new Mock<IMarketplaceDelegationRepository>();
            _restrictionCommandValidator = new RestrictionCommandValidator(_mkDelegationRepository.Object);
        }

        [Fact]
        public async Task ValidateMarketplaceRestrictionsAsync()
        {
            string errorCodeExpected = "";
            string errorMessageExpected = "";
            bool isValidexpected = true;

            // Arrange
            Dictionary<FieldTypeRestrictionValuesEnum, string> restrictionsToCheck = new();

            var restrictionCommand = new RestrictionCommand(_defaultLocales, restrictionsToCheck, _defaultOwner);

            //Act
            var result = await _restrictionCommandValidator.TestValidateAsync(restrictionCommand);

            //Assert
            result.IsValid.Should().Be(false);
            result.Errors.Any(x => x.ErrorMessage == "NumberOfDoors is required for marketplace LDA").Should().BeTrue();

            result.IsValid.Should().Be(isValidexpected);
            if (result.Errors?.Any() ?? false)
            {
                result.Errors[0].ErrorCode.Should().Be(errorCodeExpected);
                result.Errors[0].ErrorMessage.Should().Be(errorMessageExpected);
            }
        }
    }
}

GetMarketplaceRestrictions tiene esta firma:

public Dictionary<string, IEnumerable<RestrictionView>> GetMarketplaceRestrictions(List<string> mkIds, string owner)

y RestrictionView:

    public class RestrictionView
    {
        public int Code { get; set; }
        public string Name { get; set; }
        public bool Required { get; set; }
    }
