using Infrastructure;
using Omega.Business.Base.Enums;
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using System.Linq;
using System.Runtime.CompilerServices;
using static Infrastructure.InfrastructureConstants;

[assembly: InternalsVisibleTo("Ald.Omega.Dispatcher.Application.Tests")]
namespace Ald.Omega.Dispatcher.Domain
{
    public class CampaignGroupSendCustomization
    {
        public int Id { get; set; }
        public string SKU { get; set; }

        public IEnumerable<CountryDelegationSimplySQL> CountryDelegationSimplies { get; set; }
		public IEnumerable<PricingGroupSendCustomization> PricingGroups { get; set; }
		public string CampaignOmegaId { get; set; }

		public class PricingGroupSendCustomization : PricingBaseSQL
		{
            /// <summary>
            /// Customization image is stored here
            /// </summary>
            public string UrlImage { get; set; }

			public PricingGroupSendCustomization(string pricingId, int? yearKms, int? termInMonths, double monthFee, double? downPayment, FinanceModes? financeMode, string annualMileageUnit):base(pricingId,  yearKms, termInMonths, monthFee, downPayment,financeMode, annualMileageUnit)
			{
				
			}
		}
	}
    /// <summary>
    /// Campaign Group SQL Table
    /// </summary>

    public class CampaignGroupSQL : BaseEntitySQL
    {
        /// <summary>
		/// Id of the entity
		/// </summary>
        [Key]
        [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
        public new int Id 
        { 
            get;
            internal set;
        }
        /// <summary>
        /// Car
        /// </summary>		
        public CarSQL Car { get; internal set; }

        /// <summary>
        /// Plate number
        /// </summary>
        public string PlateNumber { get; internal set; }

        /// <summary>
        /// Car is in used condition
        /// </summary>
        public bool UsedCar { get; internal set; }

        /// <summary>
        /// When a campaign has a related close operation, this will be 'true'
        /// </summary>
        public bool Sold { get; internal set; }

        /// <summary>
        /// CountryCampaignId of the campaign that generated the group
        /// </summary>
        public string SKU { get; internal set; }

        /// <summary>
        /// Category of the cars included into the campaign
        /// </summary>
        public string Category { get; internal set; }


        /// <summary>
        /// Campaigns
        /// </summary>
        public IEnumerable<CampaignSQL> Campaigns { get; internal set; }
        /// <summary>
        /// SubmissionCampaignGroup FK
        /// </summary>
        public List<SubmissionCampaignGroupSQL> SubmissionCampaignGroup { get; internal set; }


        private readonly List<PricingGroupSQL> _pricingGroups;
        /// <summary>
        /// PricingGroups FK
        /// </summary>
        public IReadOnlyCollection<PricingGroupSQL> PricingGroups  => _pricingGroups;

        /// <summary>
        /// Groups
        /// </summary>
        /// 
        public List<CampaignGroupCountryDelegationSQL> _campaignGroupCountryDelegation;

        public virtual IReadOnlyCollection<CampaignGroupCountryDelegationSQL> CampaignGroupCountryDelegation => _campaignGroupCountryDelegation;


        /// <summary>
        /// Default constructor
        /// </summary>
        internal protected CampaignGroupSQL()
        {
            _pricingGroups = new List<PricingGroupSQL>();            
        }

        public CampaignGroupSQL(CarSQL car, string plateNumber,bool usedCar, bool sold, string sku, string category):this()
        {
            Car = car ?? throw new ArgumentNullException(nameof(car));
            PlateNumber = plateNumber;
            UsedCar = usedCar;
            Sold = sold;
            SKU = sku;
            Category = category;
        }

        /// <summary>
        /// Add a new pricing group to the existing ones
        /// </summary>
        /// <param name="pricingGroupSQL"></param>
        public void AddPricingGroup(PricingGroupSQL pricingGroupSQL)
        {
            if (pricingGroupSQL is null)
            {
                throw new ArgumentNullException(nameof(pricingGroupSQL));
            }

            List<PricingGroupSQL> allPrices = new List<PricingGroupSQL>();
            allPrices.Add(pricingGroupSQL);
            allPrices.AddRange(_pricingGroups);            

            ValidatePricings(allPrices);

            var instance = new PricingGroupSQL(pricingGroupSQL.PricingId, pricingGroupSQL.YearKms, pricingGroupSQL.TermInMonths, pricingGroupSQL.MonthFee, pricingGroupSQL.DownPayment, pricingGroupSQL.FinanceMode ?? FinanceModes.leasing, pricingGroupSQL.AnnualMileageUnit, pricingGroupSQL.UrlImage);

            _pricingGroups.Add(instance);
        }

        /// <summary>
        /// Remove all and all of them
        /// </summary>
        /// <param name="pricingsGroups"></param>
        /// <param name="financeMode"></param>
        public void SetPricingGroups(IEnumerable<PricingGroupSQL> pricingsGroups)
        {
            IEnumerable<PricingGroupSQL> instances = null;
            ValidatePricings(pricingsGroups);
            if (pricingsGroups?.Any() ?? false)
            {
                // first create instances to avoid partial state update
                instances = pricingsGroups.Select(t => new PricingGroupSQL(t.PricingId, t.YearKms, t.TermInMonths, t.MonthFee, t.DownPayment, t.FinanceMode ?? FinanceModes.leasing, t.AnnualMileageUnit, t.UrlImage));
            }
            _pricingGroups.Clear();
            if (instances?.Any() ?? false)
            {
                _pricingGroups.AddRange(instances);
            }
        }
        /// <summary>
        /// Remove only of the current type
        /// </summary>
        /// <param name="pricingsGroups"></param>
        /// <param name="financeMode"></param>
        public void SetPricingGroups(IEnumerable<PricingGroupSQL> pricingsGroups, FinanceModes financeMode)
        {
            IEnumerable<PricingGroupSQL> instances = null;
            ValidatePricings(pricingsGroups);
            if (pricingsGroups?.Any() ?? false)
            {
                // first create instances to avoid partial state update
                instances = pricingsGroups.Select(t => new PricingGroupSQL(t.PricingId, t.YearKms, t.TermInMonths, t.MonthFee, t.DownPayment, financeMode, t.AnnualMileageUnit, t.UrlImage));
            }
            _pricingGroups.RemoveAll(p => p.FinanceMode == financeMode);
            if (instances?.Any() ?? false)
            {
                _pricingGroups.AddRange(instances);
            }
        }

		private void ValidatePricings(IEnumerable<PricingGroupSQL> pricingsGroups)
        {
            // Validate no duplicated PricingId
            var duplicatedId = DuplicatedPricingIds(pricingsGroups);
            if (!string.IsNullOrEmpty(duplicatedId))
            {
                throw new InvalidOperationException($"The pricingId '{duplicatedId}' is duplicated.");
            }

            // Validate terms and conditions duplicated
            var duplicatedConditions = ValidateTermsAndConditions(pricingsGroups);
            if (!string.IsNullOrEmpty(duplicatedConditions))
            {
                throw new InvalidOperationException($"The pricing conditions ({duplicatedConditions}) are duplicated.");
            }
        }

        /// <summary>
        /// Validate no duplicated PricingId
        /// </summary>
        /// <returns></returns>
        private string DuplicatedPricingIds(IEnumerable<PricingGroupSQL> pricingsGroups)
        {
            if (!(pricingsGroups?.Any() ?? false))
            {
                return null;
            }

            var groups = pricingsGroups.GroupBy(p => p.PricingId).ToList();
            foreach (var g in groups)
            {
                if (g.Count() > 1)
                {
                    return g.Key;
                }
            }
            return null;
        }

        /// <summary>
        /// Validate terms and conditions duplicated
        /// </summary>
        /// <param name="pricingsGroups"></param>
        /// <returns></returns>
        private string ValidateTermsAndConditions(IEnumerable<PricingGroupSQL> pricingsGroups)
        {
            if (!(pricingsGroups?.Any() ??  false))
            {
                return null;
            }
            
            var groups = pricingsGroups.Where(p => p.TermInMonths.HasValue && p.YearKms.HasValue && p.FinanceMode == FinanceModes.leasing)
                .GroupBy(p => new { TermInMonths = p.TermInMonths, YearKms = p.YearKms, DownPayment = p.DownPayment??0})
                .ToList();

            foreach (var g in groups)
            {
                if (g.Count() > 1)
                {                    
                    return string.Format("The pricing conditions ({0},{1},{2}) are duplicated.", g.Key.TermInMonths, g.Key.YearKms, g.Key.DownPayment);
                }
            }
            return null;
        }

        public void SetCategory(string category)
        {
            Category = category;
        }

        public void SetPlateNumber(string plateNumber)
        {
            PlateNumber = plateNumber;
        }
        /// <summary>
        /// Change the current car of the campaign group
        /// </summary>
        /// <param name="car"></param>
        public void ChangeCar(CarSQL car)
        {
            Car = car;
        }

        public void RemovePricings()
        {
            _pricingGroups.Clear();
        }
        /// <summary>
        /// Group STock
        /// </summary>
        [NotMapped]
        public int CampaignGroupStock
        {
            get
            {
                return CalculateStockCampaings();
            }
        }
        [NotMapped]
        public double CampaignGroupPrice
        {
            get
            {
                if (PricingGroups != null && PricingGroups.Count() > 0)
                {
                    return PricingGroups.Min(p => p.MonthFee);
                }
                return 0;
            }
        }


        /// <summary>
        /// Calculates the Stock of the active campaigns of the group
        /// </summary>
        /// <returns></returns>
        private int CalculateStockCampaings()
        {
            if (Campaigns != null)
            {
                List<CampaignSQL> activeCampaigns = new List<CampaignSQL>();

                try
                {
                    activeCampaigns = ActiveCampaigns(DateTime.Today.Date);
                }
                catch
                {
                    throw;
                }

                return activeCampaigns.Count() > 0 ? activeCampaigns.Sum(x => (x.StockCampaign?.StockQuantity) ?? 0) : 0;
            }
            else
                return 0;
        }
        /// <summary>
        /// We take the campaign with status "Created" to assign the order. Others should be in "Deleted". New feature
        /// </summary>
        /// <param name="date"></param>
        /// <returns></returns>
        private List<CampaignSQL> ActiveCampaigns(DateTime date)
        {
            if (Campaigns == null)
            {
                throw new Exception("Campaigns field is null");
            }
            var dateForDueDate = date.AddDays(-1);
            var c = Campaigns.Where(x =>
                  ((x.LaunchDate.HasValue && x.LaunchDate.Value.Date <= date) || !x.LaunchDate.HasValue)
               && x.Draft == false
               && ((x.DueDate.HasValue && x.DueDate.Value.Date >= dateForDueDate) || !x.DueDate.HasValue)
               && x.ValidationStatus == CampaignStatus.Created.ToString());

            return c.ToList();
        }
        /// <summary>
        /// Get the campaign by order date 
        /// Active Campaigns with stock and DueDate first to finish
        /// </summary>
        /// <param name="orderDate"></param>
        /// <param name="firstCampaign">Indicate if the campaign of the order is found or gets the first one</param>
        /// <returns></returns>
        public CampaignSQL GetCampaignIdForOrder(DateTime orderDate, out bool firstCampaign)
        {
            CampaignSQL campaign = null;
            firstCampaign = false;

            if (Campaigns?.Count() > 0)
            {
                var campaigntmp = ActiveCampaigns(orderDate);
                if (campaigntmp?.Count > 0)
                {
                    campaign = campaigntmp.Where(x => x.StockCampaign.StockQuantity > 0).OrderBy(x => x.DueDate).FirstOrDefault();
                }
                if (campaign == null)
                {
                    campaign = Campaigns.FirstOrDefault();
                    if(campaign!=null)
                        firstCampaign = true;
                }
            }

            return campaign;
        }

        public void AddCountryDelegation(CountryDelegationSQL countryDelegation, string status, CampaignGroupCountryDelegationData data = null)
        {            

            if (_campaignGroupCountryDelegation == null)
                _campaignGroupCountryDelegation = new List<CampaignGroupCountryDelegationSQL>();

            var existingCD = _campaignGroupCountryDelegation.FirstOrDefault(p => p.CountryDelegation.Id == countryDelegation.Id);
            if (existingCD != null)
            {
                existingCD.Revive();
            }
            else
            {
                var instance = new CampaignGroupCountryDelegationSQL(countryDelegation, this, status, data);
                _campaignGroupCountryDelegation.Add(instance);
            }
        }

        public void UpdateData(string sKU, string category, bool sold, string plateNumber, bool usedCar)
        {
            SKU = sKU;
            Category = category;
            //To avoid set Sold by error ¿?
            //Sold = sold;
            PlateNumber = plateNumber;
            UsedCar = usedCar;
        }

        public void SetCar(CarSQL existingCarInParent)
        {
            Car = existingCarInParent;
        }

        public void Sell()
        {
            Sold = true;
        }

        public void UnSell()
        {
            Sold = false;
        }

        /// <summary>
        /// Send sell operation after failure
        /// </summary>
        /// <param name="countryDelegationId"></param>
        /// <param name="errorDetail"></param>
        public void SetSoldWithError(int countryDelegationId, string errorDetail)
        {
            var cgcd = _campaignGroupCountryDelegation.Single(p => p.CountryDelegation.Id == countryDelegationId);
            if (Sold)
            {
                cgcd.SellWithError(errorDetail);
            }
            else
            {
                throw new InvalidOperationException($"To send sold with error the campaign group should be sold");
            }
        }
    }
}
