Tengo este validator:

using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
using FluentValidation;
using System.Collections.Generic;
using System.Linq;

namespace Ald.Omega.Dispatcher.Application.Campaigns.CampaignValidation
{
    public class RestrictionCommandValidator : AbstractValidator<MetadataCommand.RestrictionCommand>
    {
        protected const string prefix = "I18NItems[0].Car.";

        List<FieldTypeRestrictionValuesEnum> basePrefixList = new() {
            FieldTypeRestrictionValuesEnum.Location,
        };

        private readonly IMarketplaceDelegationRepository _marketplaceDelegationRepository;

        public RestrictionCommandValidator(IMarketplaceDelegationRepository marketplaceDelegationRepository)
        {
            _marketplaceDelegationRepository = marketplaceDelegationRepository;

            RuleFor(p => p).Custom(ValidateRequiredFields);
        }

        private void ValidateRequiredFields(MetadataCommand.RestrictionCommand command, ValidationContext<MetadataCommand.RestrictionCommand> context)
        {
            var requiredDBFields = _marketplaceDelegationRepository.GetMarketplaceRestrictions(command.Marketplaces, command.Owner);

            foreach (var requiredDBFieldsByMk in requiredDBFields)
            {
                var requiredFieldNames = requiredDBFieldsByMk.Value.Where(x => x.Required && 
                                                                            x.Code!= FieldTypeRestrictionValuesEnum.CustomAttributesRestriction.GetHashCode())
                                                                    .Select(x => x.Name);

                var requiredWithoutValue = command.RestrictionsToCheck.Keys.Where(x => requiredFieldNames.Contains(x.ToString()) && string.IsNullOrEmpty(command.RestrictionsToCheck[x]));
                if (requiredWithoutValue?.Any() ?? false)
                {
                    foreach (var requiredField in requiredWithoutValue)
                    {
                        var prefixAux = basePrefixList.Contains(requiredField) ? "" : prefix;

                        context.AddFailure(new FluentValidation.Results.ValidationFailure(
                            $"{prefixAux}{requiredField.ToString()}",
                            $"{requiredField.ToString()} is required for marketplace {requiredDBFieldsByMk.Key}")
                        {
                            ErrorCode = $"{prefixAux}{requiredField.ToString()}"
                        });
                    }
                }
                
                //command.CustomAttributes
            }
        }
    }
}

que llama a este método del repositorio:

public Dictionary<string, IEnumerable<RestrictionView>> GetMarketplaceRestrictions(List<string> mkIds, string owner)
{
    var restrictions = new Dictionary<string, IEnumerable<RestrictionView>>();
    KeyValuePair<string, IEnumerable<RestrictionView>> cacheEntry;
    var mksDistinct = mkIds.Distinct().ToList();
    var notCachedMks = new List<string>();
    foreach (var mkId in mksDistinct)
    {
        string MARKETPLACERESTRICTIONS = $"MARKETPLACERESTRICTIONS_{mkId}_{owner}";
        if (!_memoryCache.TryGetValue(MARKETPLACERESTRICTIONS, out cacheEntry))
        {
            notCachedMks.Add(mkId); 
        }
        if(!string.IsNullOrEmpty(cacheEntry.Key))
            restrictions.Add(cacheEntry.Key, cacheEntry.Value);
    }
    using (var _dbContext = new SQLContext(connectionString))
    {
        List<string> encrypted = new List<string>();
        notCachedMks.ToList().ForEach(p => encrypted.Add(Encrypter.Encrypt(p)));
        var carMkRestrictions = _dbContext.CarMarketplaceFieldTypeRestriction
           .Where(x => encrypted.Contains(x.MarketplaceDelegationSQL.MarketplaceId)
           && x.MarketplaceDelegationSQL.CountryDelegation.Any(y => y.Owner.CountryCode == owner)
           && x.Required)
           .Select(p => new
           {
               p.FieldTypeRestriction.Code,
               Name = p.FieldTypeRestriction.Description,
               p.MarketplaceDelegationSQL.MarketplaceId,
               p.CustomAttributes
           }).GroupBy(p => p.MarketplaceId).ToDictionary(g => Encrypter.Decrytp(g.Key), g => g.Select(i => new RestrictionView()
           {
               Code = i.Code,
               Name = i.Name,
               Required = true,
               CustomAttributes = i.CustomAttributes.Split(',').Select(x=> x.Trim()).ToList(),
           }));

        foreach(var carMkRestriction in carMkRestrictions)
        {
            cacheEntry = carMkRestriction;
            var cacheEntryOptions = new MemoryCacheEntryOptions()
                // Keep in cache for this time, reset time if accessed.
                .SetAbsoluteExpiration(TimeSpan.FromDays(1));
            // Save data in cache.
            _memoryCache.Set($"MARKETPLACERESTRICTIONS_{carMkRestriction.Key}_{owner}", cacheEntry, cacheEntryOptions);

            restrictions.Add(cacheEntry.Key, cacheEntry.Value);
        }
        
    }
    return restrictions;
}

Estos son los command:

    public class MetadataCommand
    {
        public class RestrictionCommand
        {

            public RestrictionCommand(List<string> marketplaces, Dictionary<FieldTypeRestrictionValuesEnum, string> restrictionsToCheck, string owner, string location, List<CustomAttributeCommand> customAttributes)
            {
                Marketplaces = marketplaces;
                Owner = owner;
                Location = location;

                var restrictionsAux = restrictionsToCheck ?? [];
                restrictionsAux.Add(FieldTypeRestrictionValuesEnum.Location, location);
                RestrictionsToCheck = restrictionsAux;
                CustomAttributes = customAttributes;
            }

            public List<string> Marketplaces { get; }
            public Dictionary<FieldTypeRestrictionValuesEnum, string> RestrictionsToCheck { get; }
            public string Owner { get; }
            public string Location { get; }
            public List<CustomAttributeCommand> CustomAttributes { get; }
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
            this.Restrictions = new RestrictionCommand(Vehicle.AllMarketplaces, Utils.GetEnumPropertyValues(vehicle), owner, location, vehicle.CustomAttributes);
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

   public class CustomAttributeCommand
    {
        /// <summary>
        /// Constructor
        /// </summary>
        /// <param name="key"></param>
        /// <param name="value"></param>
        public CustomAttributeCommand(string key, string value)
        {
            Key = key;
            Value = value;
        }

        /// <summary>
        /// Key
        /// </summary>        
        public string Key { get; internal set; }
        /// <summary>
        /// Value
        /// </summary>        
        public string Value { get; internal set; }
    }

La idea es en ValidateRequiredFields validar las propiedades que trae la campaña (Location es de la campaña, las otras son del vehículo), y si alguna está en la tabla CarMarketplaceFieldTypeRestriction y está marcada como Required, hay que comprobar si tiene valor, y si no es así, devolver mensaje de error.

Ahora además se ha añadido un nuevo tipo en FieldTypeRestriction que es CustomAttributesRestriction (con Code=10) y un campo nuevo a la tabla CarMarketplaceFieldTypeRestriction llamado CustomAttributes, que será de tipo string y ahí vendrán los keys de los CustomAttributes que serán obligatorios.

Con lo cual, la idea es, además de la comprobación actual del campo required, hay que devolver en el repository los CustomAttributes y comprobar que existan todos los CustomAttributes devueltospor el repositorio y que estos tengan valor (estarían en command.CustomAttributes).

Te paso una foto con el esquema de BD

![image](https://github.com/user-attachments/assets/98bf5d69-6467-48b8-9cd9-41b77f3e9a82)
