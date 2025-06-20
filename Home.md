Te paso los tipos que utiliza para que adaptes el test:

using System.Collections.Generic;

namespace Ald.Omega.Dispatcher.Domain
{
    public class CountryOperationsDTO
    {
        /// <summary>
        /// Country name - ISO country name (ES, IT, DE...)
        /// </summary>
        /// <value>Country name - ISO country name (ES, IT, DE...)</value>
        public string CountryName { get; set; }

        /// <summary>
        /// List of operations
        /// </summary>
        /// <value>List of operations</value>
        public List<CountryOperationDTO> Operations { get; set; }
    }
    /// <summary>
    /// Operation detail
    /// </summary>
    public class CountryOperationDTO
    {
        /// <summary>
        /// Operation name (Submit campaign, cancel campaign, close operation...)
        /// </summary>
        /// <value>Operation name (Submit campaign, cancel campaign, close operation...)</value>
        public string Name { get; set; }

        /// <summary>
        /// Number of operations sent of this type
        /// </summary>
        /// <value>Number of operations sent of this type</value>
        public int? OperationCount { get; set; }

        /// <summary>
        /// Marketplace where the operations were sent
        /// </summary>
        /// <value>Marketplace where the operations were sent</value>
        public string MarketplaceName { get; set; }
    }
}



using Ald.Omega.Dispatcher.Domain.Enums;
using System;
using System.ComponentModel.DataAnnotations.Schema;

namespace Ald.Omega.Dispatcher.Domain
{
    /// <summary>
    /// Request Table
    /// </summary>
    public class RequestSQL : BaseEntitySQL
    {
		/// <summary>
		/// Constructor
		/// </summary>
        protected internal RequestSQL()
        {
        }

        public RequestSQL(EntityTypeEnum entityType, 
			RequestTypeEnum requestType, 			
			string entityId, 
			CountryDelegationSQL countryDelegation,
			DateTime? date = null,
			string fieldInfo1 = null, 
			string fieldInfo2 = null, 
			int? batchId = null
			) : this()
        {
            if (string.IsNullOrWhiteSpace(entityId) || entityId == "0")
            {
                throw new ArgumentException($"'{nameof(entityId)}' cannot be null or whitespace.", nameof(entityId));
            }

            EntityType = entityType;
			RequestType = requestType;
			BatchId = batchId;
			CountryDelegation = countryDelegation;
			EntityId = entityId;
            FieldInfo1 = fieldInfo1;
            FieldInfo2 = fieldInfo2;
			Date = date??DateTime.UtcNow;
		}

		/// <summary>
		/// Request Type Entity FK
		/// </summary>
        public virtual RequestTypeEnum RequestType { get; internal set; }
		/// <summary>
		/// Entity Type Entity FK
		/// </summary>
        public virtual EntityTypeEnum EntityType { get; internal set; }
		/// <summary>
		/// Entity Id
		/// </summary>
        public string EntityId { get; internal set; }     
		/// <summary>
		/// Date when the request was created
		/// </summary>
        public DateTime Date { get; internal set; }        

        /// <summary>
        /// Status of the request
        /// </summary>
        public bool Status { get; internal set; }
		///// <summary>
		///// Country Delegation Id FK
		///// </summary>
  //      public int CountryDelegationId { get; internal set; }
		/// <summary>
		/// Country Delegation Entity FK
		/// </summary>
        public virtual CountryDelegationSQL CountryDelegation { get; internal set; }
		/// <summary>
		/// Submission Entity FK
		/// </summary>
        public SubmissionSQL Submission { get; internal set; }
		/// <summary>
		/// Number of attempts we try to sent the request. Maximun 3.
		/// </summary>
		public int NumberAttempts { get; internal set; }
		/// <summary>
		/// If the request was tried 3 times we have to notified it as error. This sets if is notified or not
		/// </summary>
		public bool Notified { get; internal set; }

		/// <summary>
		/// If is a request order... is order status
		/// If is a campaign group is stock
		/// </summary>
		public string FieldInfo1 { get; private set; }
		/// <summary>		
		/// If is a campaign group is price
		/// </summary>
		public string FieldInfo2 { get; private set; }
		/// <summary>
		/// Related batch id to know when the batch is completed
		/// </summary>
		public int? BatchId { get; private set; }
		public virtual BatchSQL Batch { get; private set; }
		

        public void Processed()
        {
			Status = true;
        }

        public void SetAttemps(int value)
        {
			NumberAttempts = value;
        }

        public void IncreseAttempt()
        {
			NumberAttempts++;
		}	

        public void Notify()
        {
			Notified = true;
        }

        public virtual void Open()
        {
			Status = false;
			Date = DateTime.UtcNow;
			NumberAttempts = 0;
		}

        public void SetEntityId(string entityId)
        {
			EntityId = entityId;
		}
    }
}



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



using Ald.Omega.Dispatcher.Domain.Enums;
using Omega.Business.Extensions;
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations.Schema;
using System.Linq;

namespace Ald.Omega.Dispatcher.Domain
{
    public class MarketplaceDelegationData(string name, string apiUrl, string marketplaceId, string logoUrl, string recomendedBrowseNodes, List<CarMarketplaceFieldTypeRestrictionData> carMarketplaceFieldTypeRestrictions)
    {
        /// <summary>
        /// Name of the delegation
        /// </summary>		
        public string Name { get; private set; } = name;
        /// <summary>
        /// Api URL used to connect to the delegation
        /// </summary>		
        public string ApiUrl { get; private set; } = apiUrl;
        /// <summary>
        /// Logo URL used to show the image
        /// </summary>		
        public string LogoUrl { get; private set; } = logoUrl;
        /// <summary>
        /// Used to connect to AMZ
        /// </summary>        
        public string RecomendedBrowseNodes { get; private set; } = recomendedBrowseNodes;
        /// <summary>
        /// MarketplaceId
        /// </summary>
        public string MarketplaceId { get; internal set; } = marketplaceId;
        /// <summary>
        /// Restrictions
        /// </summary>
        public virtual List<CarMarketplaceFieldTypeRestrictionData> CarMarketplaceFieldTypeRestrictions { get; set; } = carMarketplaceFieldTypeRestrictions;
    }
    /// <summary>
    /// Market place delegation Table
    /// </summary>	
    public class MarketplaceDelegationSQL : BaseEntitySQL, IEncryptationOnlyDecrypt
    {
        internal MarketplaceDelegationSQL()
        {

        }

        public MarketplaceDelegationSQL(string name, string apiUrl, string marketplaceId, string logoUrl, string recomendedBrowseNodes = null) : this()
        {
            Name = name;
            ApiUrl = apiUrl;
            LogoUrl = logoUrl;
            RecomendedBrowseNodes = recomendedBrowseNodes;
            MarketplaceId = marketplaceId;
            CarMarketplaceFieldTypeRestrictions = new List<CarMarketplaceFieldTypeRestrictionSQL>();
        }

        /// <summary>
        /// Name of the delegation
        /// </summary>		
        public string Name { get; private set; }
        /// <summary>
        /// Api URL used to connect to the delegation
        /// </summary>		
        public string ApiUrl { get; private set; }
        /// <summary>
        /// Logo URL used to show the image
        /// </summary>		
        public string LogoUrl { get; private set; }
        /// <summary>
        /// Used to connect to AMZ
        /// </summary>        
        public string RecomendedBrowseNodes { get; private set; }
        /// <summary>
        /// List of country delegations asociated to Marketplace delegations FK
        /// </summary>
        public virtual List<CountryDelegationSQL> CountryDelegation { get; set; }

        public virtual ICollection<CarMarketplaceFieldTypeRestrictionSQL> CarMarketplaceFieldTypeRestrictions { get; private set; }

        /// <summary>
        /// Marketplace type
        /// </summary>
        [NotMapped]
        public string MarketplaceTypeComputed
        {
            get
            {
                return CarMarketplace?.MarketplaceType;
            }
        }

        /// <summary>
		/// MarketplaceId. Unique value for each marketplace delegation
		/// </summary>		
        public string MarketplaceId { get; internal set; }



        /// <summary>
        /// CarMarketplaceSQL FK
        /// </summary>
        public virtual CarMarketplaceSQL CarMarketplace { get; set; }

        public void UpdateProperties(string apiUrl, string name, string marketplaceId, string recomendedBrowseNodes, string logoUrl)
        {
            Name = name;
            ApiUrl = apiUrl;
            LogoUrl = logoUrl;
            RecomendedBrowseNodes = recomendedBrowseNodes;
            MarketplaceId = marketplaceId;
        }
        private bool _decrypted;
        public bool Decrypted => _decrypted;
        public object Decrypt()
        {
            if (!_decrypted)
            {
                MarketplaceId = Encrypter.Decrytp(MarketplaceId);
                _decrypted = true;
            }
            return this;
        }

        public void SetCarMarketplaceFieldTypeRestrictions(IEnumerable<CarMarketplaceFieldTypeRestrictionData> fieldTypeRestrictions)
        {
            ////first create instances to avoid partial state update
            //var instances = fieldTypeRestrictions?
            //    .Select(t => new CarMarketplaceFieldTypeRestrictionSQL(this, t.FieldTypeRestriction, t.Required)).ToList();

            ////update collection
            //CarMarketplaceFieldTypeRestrictions.Clear();

            //instances?.ForEach(i => AddFieldTypeRestriction(i.FieldTypeRestriction, i.Required));

            //Current data
            if (CarMarketplaceFieldTypeRestrictions.Count > 0)
            {
                foreach (var item in fieldTypeRestrictions)
                {
                    var found = CarMarketplaceFieldTypeRestrictions.SingleOrDefault(x => x.FieldTypeRestriction.Code == item.FieldTypeRestriction.Code);
                    //Update
                    if (found != null)
                    {
                        found.Required = item.Required;
                        found.CustomAttributes = item.CustomAttributes;
                    }
                    //Add
                    else
                        AddFieldTypeRestriction(item.FieldTypeRestriction, item.Required, item.CustomAttributes);
                }

                var notFound = CarMarketplaceFieldTypeRestrictions.Where(x => !fieldTypeRestrictions.Any(f => x.FieldTypeRestriction.Code == f.FieldTypeRestriction.Code)).ToList();

                if (notFound?.Count > 0)
                {
                    //Remove
                    notFound.ForEach(r => CarMarketplaceFieldTypeRestrictions.Remove(r));
                }
            }
            else
            {
                fieldTypeRestrictions?.ToList()?.ForEach(i => AddFieldTypeRestriction(i.FieldTypeRestriction, i.Required, i.CustomAttributes));
            }

        }

        internal void AddFieldTypeRestriction(FieldTypeRestrictionEnum restrictionEnumValue, bool required, string customAttributes = "")
        {
            ArgumentNullException.ThrowIfNull(restrictionEnumValue);

            if (CarMarketplaceFieldTypeRestrictions != null && CarMarketplaceFieldTypeRestrictions.Any(x => x.FieldTypeRestriction == restrictionEnumValue))
                throw new InvalidOperationException($"There restriction with name '{restrictionEnumValue}' already exists for the marketplace {MarketplaceId}.");

            var restriction = new CarMarketplaceFieldTypeRestrictionSQL(this, restrictionEnumValue, required, customAttributes);
            CarMarketplaceFieldTypeRestrictions.Add(restriction);
        }
    }
}
