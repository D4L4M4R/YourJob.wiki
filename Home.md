Tengo este validator en C#:

using Ald.Omega.Dispatcher.Application.CampaignImages;
using Ald.Omega.Dispatcher.Application.CampaignPricings.PricingsFluentValidator;
using Ald.Omega.Dispatcher.Domain;
using FluentValidation;
using System.Linq;

namespace Ald.Omega.Dispatcher.Application.Campaigns.CampaignValidation
{
    public class CampaignCreateCommandValidator : AbstractValidator<CampaignCreateCommand>
    {
        public CampaignCreateCommandValidator(IMarketplaceDelegationRepository marketplaceDelegationRepository)
        {
            // Pricings Fluent Validator
            RuleFor(p => p.Pricings).SetValidator(new PricingCreateCommandValidator());

            // Metadata Fluent Validator
            RuleFor(p => p.Metadata).SetValidator(new MetadataCommandValidator(marketplaceDelegationRepository));            

            // Dates Fluent Validator
            RuleFor(p => p.Dates).SetValidator(new DateCreateCommandValidator());

            // Stock Fluent Validator
            RuleFor(p => p.Stock).SetValidator(new StockCreateCommandValidator());

            // Images Fluent Validator
            RuleFor(p => p.Images).SetValidator(new ImageCreateCommandValidator());


            // Check multiple locales in a campaign
            RuleFor(p => p.Locales)                
                .ValidateI18itemsLocale();            

            // Validate incompatible marketplaces            
            RuleFor(p => p)
                .Must(p => p.AllMarketplaces?.Count() == 1)
                .When(p => p.IsAmz)
                .WithErrorCode("Marketplaces")
                .WithMessage("Amazon cannot be used with other marketplaces.");                       

            // Validate duplicated marketplaces            
            RuleFor(p => p.AllMarketplaces)
                .ValidateNoDuplicateMarketplaces();

            // The CampaignId couldn't be changed
            RuleFor(p => p.CampaignId) 
                .Equal(p => p.CurrentCampaignData.CurrentCampaignCountryId)
                .When(p => p.IsModification)
                .WithErrorCode("CampaignId")
                .WithMessage(p => $"'CampaignId' value cannot be modify. Previous value: '{p.CurrentCampaignData.CurrentCampaignCountryId}'.");
            
            // The CountrySource couldn't be changed
            RuleFor(p => p.CountrySource)
                .Equal(p => p.CurrentCampaignData.CurrentCountrySource)
                .When(p => p.IsModification)
                .WithErrorCode("CountrySource")
                .WithMessage(p => $"'CountrySource' value cannot be modify. Previous value: '{p.CurrentCampaignData.CurrentCountrySource}'.");

            // **Data annotations validations**

            // CampaignId length cannot be greater than 40 chars
            RuleFor(p => p.CampaignId.Length)
                .LessThanOrEqualTo(40)
                .When(p => !string.IsNullOrEmpty(p.CampaignId))
                .WithErrorCode("CampaignId")
                .WithMessage("The 'CampaignId' length cannot be greater than 40 chararcters.");

            // CampaignId required
            RuleFor(p => p.CampaignId)
                .NotEmpty()
                .WithErrorCode("CampaignId")
                .WithMessage("The 'CampaignId' field is required.");            

            // CountrySource  required
            RuleFor(p => p.CountrySource)
                .NotEmpty()
                .WithErrorCode("CountrySource")
                .WithMessage("The 'CountrySource' field is required.");

            // MarketplaceId  required
            RuleFor(p => p.MarketplaceId)
                .NotEmpty()
                .WithErrorCode("MarketplaceId")
                .WithMessage("The 'MarketplaceId' field is required.");
        }       
    }
}

Que valida esta clase:

using Ald.Omega.Dispatcher.Application.CampaignImages;
using Ald.Omega.Dispatcher.Domain;
using Omega.Business.Models.Campaign.Creation;
using System;
using System.Collections.Generic;
using static Ald.Omega.Dispatcher.Application.Campaigns.CampaignCreateCommand.CampaignCreationSecurityData;

namespace Ald.Omega.Dispatcher.Application.Campaigns
{
    [Serializable]
    public class CampaignCreateCommand : CreateCommandBase
    {
        /// <summary>
        /// Command for campaign creation
        /// </summary>
        /// <param name="campaignId"></param>
        /// <param name="aSIN"></param>
        /// <param name="countrySource"></param>
        /// <param name="marketplaceId"></param>
        /// <param name="secondaryMarketplaces"></param>
        /// <param name="draft"></param>        
        /// <param name="locales"></param>
        /// <param name="owner"></param>        
        /// <param name="pricingsCommand"></param>
        /// <param name="images"></param>
        /// <param name="metadataCommand"></param>
        /// <param name="dateCommand"></param>
        /// <param name="stockCommand"></param>
        /// <param name="currentCampaignDataCommand"></param>
        public CampaignCreateCommand(string campaignId,
                                     string aSIN,
                                     string countrySource,
                                     string marketplaceId,
                                     List<string> secondaryMarketplaces,
                                     bool? draft,
                                     List<string> locales,
                                     string owner,
                                     PricingCreateCommand pricingsCommand,
                                     ImageCreateCommand imageCommand,
                                     MetadataCommand metadataCommand,
                                     DateCreateCommand dateCommand,
                                     StockCreateCommand stockCommand,
                                     CurrentCampaignDataCommand currentCampaignDataCommand = null,
                                     List<MarketplaceMetadataCommand> marketplaceMetadataCommand = null,
                                     List<CreateMarketplacePricesCommand> mkPricingsCommand = null) : base(marketplaceId, secondaryMarketplaces)
        {
            CampaignId = campaignId;
            ASIN = aSIN;
            CountrySource = countrySource;
            Draft = draft;
            Locales = locales;
            Owner = owner;
            Pricings = pricingsCommand ?? throw new System.ArgumentNullException(nameof(pricingsCommand));
            Images = imageCommand ?? throw new System.ArgumentNullException(nameof(imageCommand));
            Metadata = metadataCommand ?? throw new System.ArgumentNullException(nameof(metadataCommand));
            Dates = dateCommand ?? throw new System.ArgumentNullException(nameof(dateCommand));
            Stock = stockCommand ?? throw new System.ArgumentNullException(nameof(stockCommand));
            MarketplaceMetadata = marketplaceMetadataCommand;
            CurrentCampaignData = currentCampaignDataCommand;
            MkPricingsCommand = mkPricingsCommand;
        }

        /// <summary>
        /// Country ID for the campaign. Will be used to link to internal country offers
        /// </summary>        
        public string CampaignId { get; internal set; }

        /// <summary>
        /// ASIN generated by marketplace
        /// </summary>
        public string ASIN { get; internal set; }

        /// <summary>
        /// Country Source
        /// </summary>        
        public string CountrySource { get; internal set; }

        /// <summary>
        /// Sets if the campaign is a darft or not
        /// </summary>		
        public bool? Draft { get; internal set; }

        /// <summary>
        /// 
        /// </summary>
        public List<string> Locales { get; internal set; }
        /// <summary>
        /// Owner
        /// </summary>        
        public string Owner { get; internal set; }

        /// <summary>
        /// Pricing Create Command
        /// </summary>
        public PricingCreateCommand Pricings { get; internal set; }

        /// <summary>
        /// Image command
        /// </summary>
        public ImageCreateCommand Images { get; internal set; }

        /// <summary>
        /// Metadata command: campaign and I18NItems fields used in both creation and modification
        /// </summary>
        public MetadataCommand Metadata { get; internal set; }

        /// <summary>
        /// Dates command: campaign LaunchDate and DueDate
        /// </summary>
        public DateCreateCommand Dates { get; internal set; }

        /// <summary>
        /// Stock command
        /// </summary>
        public StockCreateCommand Stock { get; internal set; }

        public List<MarketplaceMetadataCommand> MarketplaceMetadata { get; internal set; }

        public List<CreateMarketplacePricesCommand> MkPricingsCommand { get; internal set; }

        public CurrentCampaignDataCommand CurrentCampaignData { get; }

        /// <summary>
        /// Full information received through the API to store it into cosmos
        /// </summary>
        public CampaignModelCreationDTO CampaignModel { get; private set; }


        /// <summary>
        /// SetCampaignCountrySource -> In a modification the campaignid and countrysource can't be modified        
        /// </summary>
        /// <param name="campaignId"></param>
        /// <param name="countrySource"></param>
        public void SetCampaignCountrySource(string campaignId, string countrySource)
        {
            //The campaignId and CountrySource can't be modified
            CampaignId = campaignId;
            CountrySource = countrySource;
        }
        /// <summary>
        /// To map easily to cosmos we add the full campaign model
        /// </summary>
        /// <param name="campaignModel"></param>
        internal void SetCampaignModel(CampaignModelCreationDTO campaignModel)
        {
            CampaignModel = campaignModel;
        }
        /// <summary>
        /// Campaign creation security data
        /// </summary>
        public CampaignCreationSecurityData CampaignCreationData { get; private set; }
        public void SetOtherData(List<CountryDelegationSecurityData> countryDelegations, string ownerClaim, int? batchId)
        {
            CampaignCreationData = new CampaignCreationSecurityData(countryDelegations, ownerClaim, batchId);
        }
        /// <summary>
        /// Represents the additional information needed for the creation
        /// </summary>
        public class CampaignCreationSecurityData
        {
            /// <summary>
            /// Const
            /// </summary>
            /// <param name="countryDelegations"></param>
            /// <param name="ownerClaim"></param>
            /// <param name="batchId"></param>
            public CampaignCreationSecurityData(List<CountryDelegationSecurityData> countryDelegations, string ownerClaim, int? batchId)
            {
                CountryDelegations = countryDelegations;
                OwnerClaim = ownerClaim;
                BatchId = batchId;
            }
            /// <summary>
            /// CountryDelegations
            /// </summary>
            public List<CountryDelegationSecurityData> CountryDelegations { get; internal set; }
            /// <summary>
            /// OwnerClaim
            /// </summary>
            public string OwnerClaim { get; private set; }
            /// <summary>
            /// BatchId
            /// </summary>
            public int? BatchId { get; private set; }
        }

        public bool IsModification
        {
            get { return CurrentCampaignData != null; }
        }


        public class CurrentCampaignDataCommand
        {
            /// <summary>
            /// Constructor
            /// </summary>
            /// <param name="currentOmegaId"></param>
            /// <param name="currentCampaignCountryId"></param>
            /// <param name="currentCountrySource"></param>
            public CurrentCampaignDataCommand(string currentOmegaId, string currentCampaignCountryId, string currentCountrySource)
            {
                this.CurrentOmegaId = currentOmegaId;
                this.CurrentCampaignCountryId = currentCampaignCountryId;
                this.CurrentCountrySource = currentCountrySource;
            }

            /// <summary>
            /// It's needed to check Plate Number
            /// </summary>
            public string CurrentOmegaId { get; internal set; }
            /// <summary>
            /// To check if CampaignCountryId has changed
            /// </summary>
            public string CurrentCampaignCountryId { get; internal set; }
            /// <summary>
            /// To check if CountrySource has changed
            /// </summary>
            public string CurrentCountrySource { get; internal set; }
            /// <summary>
            /// Is modification operation?
            /// </summary>

        }
    }
}

Que hereda de esta:

using Ald.Omega.Dispatcher.Domain.Enums;
using Omega.Business.Enums;
using System.Collections.Generic;
using System.Linq;

namespace Ald.Omega.Dispatcher.Application
{  
	public abstract class CreateCommandBase
    {
        protected CreateCommandBase() { }
		protected CreateCommandBase(string marketplaceId, List<string> secondaryMarketplaces)
		{
			MarketplaceId = marketplaceId;
			SecondaryMarketplaces = secondaryMarketplaces;
		}

		/// <summary>
		/// MarketplaceId where the campaing will be published
		/// </summary>        
		public string MarketplaceId { get; set; }

        /// <summary>
        /// Secondary MarketplaceIds where the campaing will be published after it has been published in the main marketplace
        /// </summary>		
        public List<string> SecondaryMarketplaces { get; set; }
        /// <summary>
        /// If it's Amz/Mock
        /// </summary>
        /// <returns></returns>
        public bool IsAmz
        {
            get
            {
                return AllMarketplaces.Any(p => p == MarketplaceEnum.Spain.MarketplaceId
                    || p == MarketplaceEnum.France.MarketplaceId
                    || p == MarketplaceEnum.Italy.MarketplaceId
                    || p == MarketplaceEnum.Germany.MarketplaceId
                    || p == MarketplaceEnum.Mock.MarketplaceId);
            }
        }

        /// <summary>
        /// All the marketplaces
        /// </summary>
        public List<string> AllMarketplaces
        {
            get
            {
                var list = new List<string>()
                {
                    MarketplaceId
                };
                if (SecondaryMarketplaces?.Any() ?? false)
                {
                    list.AddRange(SecondaryMarketplaces);
                }
                return list;

            }
        }

        /// <summary>
        /// Some marketplace duplicated
        /// </summary>
        public bool Duplicated
        {
            get
            {
                if (AllMarketplaces?.Any() ?? false)
                {
                    return AllMarketplaces.Distinct().Count() != AllMarketplaces.Count();
                }
                return false;
            }
        }
    }
}

Teniendo en cuenta estas clases:

    public class CreateMarketplacePricesCommand(string marketplaceId, List<string> availableFinanceModes, List<PricingCampaignModel> pricingsModel, List<SalePriceModel> salePriceModel, List<LoanPriceModel> loanPriceModel)
    {
        public string MarketplaceId { get; set; } = marketplaceId;
        public List<PricingCampaignModel> PricingsModel { get; set; } = pricingsModel;
        public List<SalePriceModel> SalePriceModel { get; set; } = salePriceModel;
        public List<LoanPriceModel> LoanPriceModel { get; set; } = loanPriceModel;
        public List<string> AvailableFinanceModes { get; set; } = availableFinanceModes;
    }

namespace Omega.Business.Models.Campaign;

public class PricingCampaignModel : PricingBaseModel, IEquatable<PricingCampaignModel>
{
    public string AnnualMileageUnit { get; set; }

    public int? YearKms { get; set; }

    public int? TermInMonths { get; set; }

    public double? MonthFee { get; set; }

    public double? MonthFeeExcludingTaxes { get; set; }

    public string DebitInterest { get; set; }

    public string EffectiveInterest { get; set; }

    public string TotalAmountToBePaid { get; set; }

    public string ExcessMileageRate { get; set; }

    public string UnderMileageRate { get; set; }

    public List<ServiceRatesModel> ServiceRates { get; set; }

    public override bool Equals(object obj)
    {
        if (obj is PricingCampaignModel pricingCampaignModel && base.PricingId == pricingCampaignModel.PricingId && YearKms == pricingCampaignModel.YearKms && TermInMonths == pricingCampaignModel.TermInMonths && MonthFee == pricingCampaignModel.MonthFee && MonthFeeExcludingTaxes == pricingCampaignModel.MonthFeeExcludingTaxes && ExcessMileageRate == pricingCampaignModel.ExcessMileageRate && UnderMileageRate == pricingCampaignModel.UnderMileageRate && TotalAmountToBePaid == pricingCampaignModel.TotalAmountToBePaid && DebitInterest == pricingCampaignModel.DebitInterest && EffectiveInterest == pricingCampaignModel.EffectiveInterest && AnnualMileageUnit == pricingCampaignModel.AnnualMileageUnit && base.DownPayment == pricingCampaignModel.DownPayment)
        {
            return ServiceRates == pricingCampaignModel.ServiceRates;
        }

        return false;
    }

    public bool Equals([AllowNull] PricingCampaignModel other)
    {
        if ((object)other == null)
        {
            return false;
        }

        if ((object)this == other)
        {
            return true;
        }

        return EqualProperties(this, other);
    }

    private static bool EqualProperties(PricingCampaignModel x, PricingCampaignModel y)
    {
        if (x.PricingId != y.PricingId || x.YearKms != y.YearKms || x.TermInMonths != y.TermInMonths || x.MonthFee != y.MonthFee || x.AnnualMileageUnit != y.AnnualMileageUnit || x.MonthFeeExcludingTaxes != y.MonthFeeExcludingTaxes || x.ExcessMileageRate != y.ExcessMileageRate || x.UnderMileageRate != y.UnderMileageRate || x.TotalAmountToBePaid != y.TotalAmountToBePaid || x.DebitInterest != y.DebitInterest || x.EffectiveInterest != y.EffectiveInterest || x.DownPayment != y.DownPayment || !(x?.ServiceRates?.ToList()).EqualsExtended(y?.ServiceRates?.ToList()))
        {
            return false;
        }

        return true;
    }

    public override int GetHashCode()
    {
        HashCode hashCode = default(HashCode);
        hashCode.Add(YearKms);
        hashCode.Add(TermInMonths);
        hashCode.Add(MonthFee);
        hashCode.Add(base.DownPayment);
        hashCode.Add(DebitInterest);
        hashCode.Add(EffectiveInterest);
        hashCode.Add(TotalAmountToBePaid);
        hashCode.Add(ExcessMileageRate);
        hashCode.Add(UnderMileageRate);
        hashCode.Add(AnnualMileageUnit);
        hashCode.Add(ServiceRates);
        return hashCode.ToHashCode();
    }

    public static bool operator ==(PricingCampaignModel left, PricingCampaignModel right)
    {
        return EqualityComparer<PricingCampaignModel>.Default.Equals(left, right);
    }

    public static bool operator !=(PricingCampaignModel left, PricingCampaignModel right)
    {
        return !(left == right);
    }
}

namespace Omega.Business.Models.Campaign;

public class SalePriceModel : IEquatable<SalePriceModel>
{
    public string PricingId { get; set; }

    public double? Price { get; set; }

    public double? PriceExcludingTaxes { get; set; }

    public string Type { get; set; }

    public override bool Equals(object obj)
    {
        SalePriceModel salePriceModel = obj as SalePriceModel;
        if (salePriceModel == null)
        {
            return false;
        }

        if (PricingId == salePriceModel.PricingId && Price == salePriceModel.Price && PriceExcludingTaxes == salePriceModel.PriceExcludingTaxes)
        {
            return Type == salePriceModel.Type;
        }

        return false;
    }

    public bool Equals([AllowNull] SalePriceModel other)
    {
        if ((object)other == null)
        {
            return false;
        }

        if ((object)this == other)
        {
            return true;
        }

        return EqualProperties(this, other);
    }

    private static bool EqualProperties(SalePriceModel x, SalePriceModel y)
    {
        if (x.PricingId != y.PricingId || x.Price != y.Price || x.PriceExcludingTaxes != y.PriceExcludingTaxes || x.Type != y.Type)
        {
            return false;
        }

        return true;
    }

    public override int GetHashCode()
    {
        return HashCode.Combine(PricingId, Price, Type);
    }

    public static bool operator ==(SalePriceModel left, SalePriceModel right)
    {
        return EqualityComparer<SalePriceModel>.Default.Equals(left, right);
    }

    public static bool operator !=(SalePriceModel left, SalePriceModel right)
    {
        return !(left == right);
    }
}

namespace Omega.Business.Models.Campaign;

public class LoanPriceModel : PricingBaseModel, IEquatable<LoanPriceModel>
{
    public int? TermInMonths { get; set; }

    public double? MonthFee { get; set; }

    public double? MonthFeeExcludingTaxes { get; set; }

    public string DebitInterest { get; set; }

    public string EffectiveInterest { get; set; }

    public string TotalAmountToBePaid { get; set; }

    public List<ServiceRatesModel> ServiceRates { get; set; }

    public override bool Equals(object obj)
    {
        if (obj as LoanPriceModel == null)
        {
            return false;
        }

        if (obj is LoanPriceModel loanPriceModel && base.PricingId == loanPriceModel.PricingId && TermInMonths == loanPriceModel.TermInMonths && MonthFee == loanPriceModel.MonthFee && MonthFeeExcludingTaxes == loanPriceModel.MonthFeeExcludingTaxes && base.DownPayment == loanPriceModel.DownPayment && TotalAmountToBePaid == loanPriceModel.TotalAmountToBePaid && DebitInterest == loanPriceModel.DebitInterest && EffectiveInterest == loanPriceModel.EffectiveInterest)
        {
            return ServiceRates == loanPriceModel.ServiceRates;
        }

        return false;
    }

    public bool Equals([AllowNull] LoanPriceModel other)
    {
        if ((object)other == null)
        {
            return false;
        }

        if ((object)this == other)
        {
            return true;
        }

        return EqualProperties(this, other);
    }

    private static bool EqualProperties(LoanPriceModel x, LoanPriceModel y)
    {
        if (x.PricingId != y.PricingId || x.TermInMonths != y.TermInMonths || x.MonthFee != y.MonthFee || x.DownPayment != y.DownPayment || x.MonthFeeExcludingTaxes != y.MonthFeeExcludingTaxes || x.TotalAmountToBePaid != y.TotalAmountToBePaid || x.DebitInterest != y.DebitInterest || x.EffectiveInterest != y.EffectiveInterest || !(x?.ServiceRates?.ToList()).EqualsExtended(y?.ServiceRates?.ToList()))
        {
            return false;
        }

        return true;
    }

    public override int GetHashCode()
    {
        return HashCode.Combine(base.PricingId, TermInMonths, MonthFee, base.DownPayment, ServiceRates);
    }

    public static bool operator ==(LoanPriceModel left, LoanPriceModel right)
    {
        return EqualityComparer<LoanPriceModel>.Default.Equals(left, right);
    }

    public static bool operator !=(LoanPriceModel left, LoanPriceModel right)
    {
        return !(left == right);
    }
}

Necesito validar List<CreateMarketplacePricesCommand> mkPricingsCommand en el validator, para que compruebe que el MarketplaceId de mkPricingsCommand sea el MarketplaceId de CampaignCreateCommand ó esté en SecondaryMarketplaces