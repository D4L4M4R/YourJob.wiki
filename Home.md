Este es el test que llevo:

using Ald.Omega.Dispatcher.Domain;
using Moq;
using RepositorySQLServer;
using RepositorySQLServer.Repositories;
using RepositorySQLServerTest.Helper;
using System;
using System.Diagnostics.CodeAnalysis;
using Xunit;
using static Infrastructure.InfrastructureConstants;
using System.Threading.Tasks;
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using FluentAssertions;
using Ald.Omega.Dispatcher.Domain.Enums;
using Infrastructure;
using System.Linq;

namespace RepositorySQLServerTest
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class CampaignOfferRepositoryTest_L1
    {
        private readonly Mock<CampaignOfferRepository> _campaignOfferRepository;

        public CampaignOfferRepositoryTest_L1()
        {
            var configuration = TestHelper.GetIConfigurationRoot();

            _campaignOfferRepository = new Mock<CampaignOfferRepository>(configuration)
            {
                CallBase = true
            };
        }

        [Fact]
        public async Task AddWithEvolutionAsync_ShouldReturnExpected()
        {
            // Arrange
            var now = DateTime.UtcNow;

            var campaign = NewCampaignSQL();

            var offer = new CampaignOfferSQL
            {
                Id = 1,
                QuoteId = "QUOTE001",
                LaunchDate = now.AddDays(-1),
                DueDate = now.AddDays(1),
                Campaign = campaign
            };

            var connection = new SqliteConnection("DataSource=:memory:");
            var options = new DbContextOptionsBuilder<SQLContext>().UseSqlite(connection).Options;

            using (var context = new SQLContext(options))
            {
                context.Database.OpenConnection();
                context.Database.EnsureCreated();

                context.Campaigns.Add(campaign);
                context.SaveChanges();

                var owner = context.Owners.Single();
                var cg = context.CampaignGroup.Where(x=> x.Id == 1).FirstOrDefault();
                Assert.NotNull(cg);

                cg.AddCountryDelegation(new CountryDelegationSQL() { Id = 1, Owner = owner }, null, null);
                context.SaveChanges();

                // Act
                var result = await _campaignOfferRepository.Object.AddWithEvolutionAsyncWithContext(context, offer, campaign);

                // Assert
                var dbOffer = await context.CampaignOffer.FindAsync(1);
                var evolution = await context.EntitiesEvolutions.FirstOrDefaultAsync(x => x.EntityId == 1 && x.EntityType == EntityTypeEnum.CampaignOffer);

                dbOffer.Should().NotBeNull();
                dbOffer.Status.Should().Be(CampaignOfferStatusEnum.Published.ToString());

                evolution.Should().NotBeNull();
                result.Should().BeEquivalentTo(dbOffer);
            }
        }

        private CampaignSQL NewCampaignSQL()
        {
            var owner = new OwnerSQL()
            {
                Id = 1,
                CountryCode = "ES",
                Locale = "ES",
                Name = "Test",
                Subscription = "Sub"
            };

            var cg = new CampaignGroupSQL()
            {
                Id = 1,
                Car = new CarSQL("1.5 cti", "-", "-", "-",
                        new CampaignParentSQL()
                        {
                            Id = 1,
                            BodyStyle = "BodyStyle",
                            BrandName = "Toyota",
                            ModelName = "Prius",
                            Owner = owner,
                            ModelYearRange = "2015-2016",
                            MaximumOutputPower = "250",
                            TransmissionType = "manual",
                            FuelType = "Diesel",
                            DriveSystem = "manual",
                            SKU = "GSA256894"
                        }),
                SKU = "GSA2963014"
            };

            var country = new CountrySQL() { CountryCode = "ES", Owner = owner, Locale = "ES", Name = "Spain", Active = true };
            var c = new CampaignSQL("1234", 1, "1234", country: country, campaignGroup: cg, InfrastructureConstants.EUR)
            {
                Id = 1
            };
            return c;
        }
    }
}

Me está dando este error:

Message: 
System.InvalidOperationException : Unable to track an entity of type 'CountryDelegationSQL' because alternate key property 'OwnerId' is null. If the alternate key is not used in a relationship, then consider using a unique index instead. Unique indexes may contain nulls, while alternate keys may not.

  Stack Trace: 
NullableKeyIdentityMap`1.Add(InternalEntityEntry entry)
StateManager.StartTracking(InternalEntityEntry entry)
InternalEntityEntry.SetEntityState(EntityState oldState, EntityState newState, Boolean acceptChanges, Boolean modifyProperties)
InternalEntityEntry.SetEntityState(EntityState entityState, Boolean acceptChanges, Boolean modifyProperties, Nullable`1 forceStateWhenUnknownKey, Nullable`1 fallbackState)
EntityGraphAttacher.PaintAction(EntityEntryGraphNode`1 node)
EntityEntryGraphIterator.TraverseGraph[TState](EntityEntryGraphNode`1 node, Func`2 handleNode)
EntityEntryGraphIterator.TraverseGraph[TState](EntityEntryGraphNode`1 node, Func`2 handleNode)
EntityGraphAttacher.AttachGraph(InternalEntityEntry rootEntry, EntityState targetState, EntityState storeGeneratedWithKeySetTargetState, Boolean forceStateWhenUnknownKey)
NavigationFixer.NavigationCollectionChanged(InternalEntityEntry entry, INavigationBase navigationBase, IEnumerable`1 added, IEnumerable`1 removed)
InternalEntityEntryNotifier.NavigationCollectionChanged(InternalEntityEntry entry, INavigationBase navigationBase, IEnumerable`1 added, IEnumerable`1 removed)
ChangeDetector.DetectNavigationChange(InternalEntityEntry entry, INavigationBase navigationBase)
ChangeDetector.LocalDetectChanges(InternalEntityEntry entry)
ChangeDetector.DetectChanges(IStateManager stateManager)
ChangeTracker.DetectChanges()
ChangeTracker.TryDetectChanges()
ChangeTracker.Entries()
SQLContext.EnumerationAsUnchanged() line 756
SQLContext.SaveChanges() line 379
CampaignOfferRepositoryTest_L1.AddWithEvolutionAsync_ShouldReturnExpected() line 97
--- End of stack trace from previous location ---


Se usan estas clases:

using Ald.Omega.Dispatcher.Domain.Enums;
using Omega.Business.Extensions;
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations.Schema;
using System.Runtime.CompilerServices;


[assembly: InternalsVisibleTo("Plasma2API.Services.Test")]
namespace Ald.Omega.Dispatcher.Domain
{



    /// <summary>
    /// Country delegation SQL Table
    /// </summary>	
    public class CountryDelegationSQL : BaseEntitySQL, IEncryptationOnlyDecrypt
	{
		public class CountryDelegationEmailData
		{
			public CountryDelegationEmailData(string mailFrom, string mailApiKey, string apiSecret, string countryContact)
			{
				MailFrom = mailFrom;
				MailApiKey = mailApiKey;
				ApiSecret = apiSecret;
				CountryContact = countryContact;				
			}

			/// <summary>
			/// Mail from we sent the email
			/// </summary>
			public string MailFrom { get; internal set; }
			/// <summary>
			/// Mailjet Api Key
			/// </summary>
			public string MailApiKey { get; internal set; }

			/// <summary>
			/// Mailjet API secret
			/// </summary>
			public string ApiSecret { get; internal set; }

			/// <summary>
			/// People of contact of the country
			/// </summary>
			public string CountryContact { get; internal set; }
		
		}

		public static readonly CountryDelegationSQL Spain = new(null, new MarketplaceDelegationSQL("AMZ", "http://localhost/test", "AMZ", "-"));
       

        internal CountryDelegationSQL()
        {
			
		}

		public CountryDelegationSQL(OwnerSQL owner, MarketplaceDelegationSQL marketplace, string aWSAccessKeyId = "", string secretKey = "", string mWSAuthToken = "", string sellerId = "",string amzPayAWSAccessKeyId = "", string amzPaySecretKey = "", string amzPaySellerId = "", string amzPayClientId = "",  bool sendParentToo = true, bool active = true, CountryDelegationEmailSQL countryDelegationEmail = null, bool canAcceptDenied = false, bool readOrders = false, string countryMarketplaceId = "")
		{
			Owner = owner;
			MarketplaceDelegation = marketplace;
			AWSAccessKeyId = aWSAccessKeyId;
			SecretKey = secretKey;
			MWSAuthToken = mWSAuthToken;
			SellerId = sellerId;
			AmzPayAWSAccessKeyId = amzPayAWSAccessKeyId;
			AmzPaySecretKey = amzPaySecretKey;
			AmzPaySellerId = amzPaySellerId;
			AmzPayClientId = amzPayClientId;
			SendParentToo = sendParentToo;
			Active = active;
			CountryDelegationEmail = countryDelegationEmail;
			CanAcceptDenied = canAcceptDenied;
			ReadOrders = readOrders;
			CountryMarketplaceId = countryMarketplaceId;
		}		

        public void SetCountryDelegationEmail(CountryDelegationEmailData countryDelegationEmail)
		{
			CountryDelegationEmail = (CountryDelegationEmailSQL)new CountryDelegationEmailSQL(countryDelegationEmail.MailFrom, countryDelegationEmail.MailApiKey, countryDelegationEmail.ApiSecret, countryDelegationEmail.CountryContact);			
		}

		public void SetTemplates(List<EmailTemplateConfigSQL> templates)
		{
			CountryDelegationEmail.SetEmailTemplates(templates);
		}

		public void AddDefaultTemplateData(OwnerSQL owner)
		{
			if (CountryDelegationEmail == null)
			{
				throw new NullReferenceException("The default Email Delegation can't be null");
			}

			var templates = new List<EmailTemplateConfigSQL>();
			if (owner.SubCountries != null)
			{
				foreach (var country in owner.SubCountries)
				{
					templates.Add(new EmailTemplateConfigSQL(country, "Confirm Template", 1338130, EmailTypeEnum.ConfirmOrder.Code));
					templates.Add(new EmailTemplateConfigSQL(country, "Remind Template", 1338170, EmailTypeEnum.ReminderOrder.Code));
					templates.Add(new EmailTemplateConfigSQL(country, "Cancel Order Template", 1338195, EmailTypeEnum.CancelOrder.Code));
					templates.Add(new EmailTemplateConfigSQL(country, "Request Error Template", 602800, EmailTypeEnum.RequestError.Code, toMail: "ruben.garrido-servicioext@aldautomotive.com", toName: "Ruben Garrido"));
				}
				CountryDelegationEmail.SetEmailTemplates(templates);
			}
		}

	
		/// <summary>
		/// AWSAccessKeyId
		/// </summary>		
		public string AWSAccessKeyId { get; internal set; }
		
		/// <summary>
		/// Secret key to conect AMZ
		/// </summary>		
		public string SecretKey { get; internal set; }
		

		/// <summary>
		/// MWSAuthToken to connect to AMZ
		/// </summary>		
		public string MWSAuthToken { get; internal set; }

		
		/// <summary>
		/// Seller Id of AMZ
		/// </summary>		
		public string SellerId { get; internal set; }
		
		/// <summary>
		/// Amz Pay AWS access key
		/// </summary>		
		public string AmzPayAWSAccessKeyId { get; internal set; }
		
		/// <summary>
		/// AMZ pay secret
		/// </summary>		
		public string AmzPaySecretKey { get; internal set; }
		
		/// <summary>
		/// Amz Pay Seller Id
		/// </summary>		
		public string AmzPaySellerId { get; internal set; }
		
		/// <summary>
		/// Amazon client Id
		/// </summary>		
		public string AmzPayClientId { get; internal set; }		
		/// <summary>
		/// If Country Delegation is Active
		/// </summary>
		public bool Active { get; set; }
		/// <summary>
		/// Last time we read an order for this country delegation
		/// </summary>
		public DateTime LastTimeOrderRead { get; set; }
		/// <summary>
		/// Indicates if the orders should be read from the marketplace
		/// </summary>
		public bool ReadOrders { get; set; }
		/// <summary>
		/// Auth token
		/// </summary>
		[NotMapped]
		public string AuthToken { get; set; }

		/// <summary>
		/// Send Parent Too
		/// </summary>		
		public bool SendParentToo { get; internal set; }

        /// <summary>
        /// Country Marketplace Id
        /// </summary>
     	public string CountryMarketplaceId { get; set; }		

		/// <summary>
		/// Decrypt sensible data
		/// Alloy patch order status from 'Denied' to 'Accepted'
		/// </summary>
		public bool CanAcceptDenied { get; set; }		

		/// <summary>
		/// Entity Country FK
		/// </summary>
		public virtual OwnerSQL Owner { get; internal set; }

		/// <summary>
		/// Marketplace Delegation FK
		/// </summary>
		public virtual MarketplaceDelegationSQL MarketplaceDelegation { get; internal /*for testing*/ set; }

		/// <summary>
		/// Country delegation Email FK
		/// </summary>		
		public virtual CountryDelegationEmailSQL CountryDelegationEmail { get; private set; }

		private bool _decrypted;
		public bool Decrypted => _decrypted;

		public bool SendRequest { get; internal set; }

        private readonly List<CampaignGroupCountryDelegationSQL> _campaignGroupCountryDelegations = null;
        /// <summary>
        /// CampaignGroupCountryDelegationSQL FK
        /// </summary>
        public IReadOnlyCollection<CampaignGroupCountryDelegationSQL> CampaignGroupCountryDelegations => _campaignGroupCountryDelegations;

        /// <summary>
        /// Decrypt sensible data 
        /// </summary>
        /// <returns></returns>
        public object Decrypt()
		{
			if (!_decrypted)
			{
				this.AWSAccessKeyId = Encrypter.Decrytp(AWSAccessKeyId);
				this.SecretKey = Encrypter.Decrytp(SecretKey);
				this.SellerId = Encrypter.Decrytp(SellerId);
				this.MWSAuthToken = Encrypter.Decrytp(MWSAuthToken);
				this.AmzPayAWSAccessKeyId = Encrypter.Decrytp(AmzPayAWSAccessKeyId);
				this.AmzPaySecretKey = Encrypter.Decrytp(AmzPaySecretKey);
				this.AmzPaySellerId = Encrypter.Decrytp(AmzPaySellerId);
				this.AmzPayClientId = Encrypter.Decrytp(AmzPayClientId);
				if (MarketplaceDelegation != null)
				{
					MarketplaceDelegation = MarketplaceDelegation.Decrypt() as MarketplaceDelegationSQL;

				}
				_decrypted = true;
			}
			return this;
		}
		
		public void RemoveCountryDelegationEmail()
		{
			if (CountryDelegationEmail != null)
			{
				RemoveEmailTemplates();
			}

			CountryDelegationEmail = null;
		}

		internal void RemoveEmailTemplates()
		{
			CountryDelegationEmail.DeleteTemplates();
		}		
	}
}


using Infrastructure;
using Omega.Business.Base.Enums;
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using System.Runtime.CompilerServices;
using static Infrastructure.InfrastructureConstants;

[assembly: InternalsVisibleTo("Ald.Omega.Dispatcher.Application.Tests")]
namespace Ald.Omega.Dispatcher.Domain
{
    [ExcludeFromCodeCoverage]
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
                instances = pricingsGroups.Select(t => new PricingGroupSQL(t.PricingId, t.YearKms, t.TermInMonths, t.MonthFee, t.DownPayment, t.FinanceMode ?? FinanceModes.leasing, t.AnnualMileageUnit, t.UrlImage, t.Type));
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
                instances = pricingsGroups.Select(t => new PricingGroupSQL(t.PricingId, t.YearKms, t.TermInMonths, t.MonthFee, t.DownPayment, financeMode, t.AnnualMileageUnit, t.UrlImage, t.Type));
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
        public void RemoveCountryDelegation(int countryDelegationId)
        {
            var item = _campaignGroupCountryDelegation.SingleOrDefault(p => p.CountryDelegation.Id == countryDelegationId);
            _campaignGroupCountryDelegation.Remove(item);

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
