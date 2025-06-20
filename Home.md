
using Ald.Omega.Dispatcher.Domain.Enums;
using System;

namespace Ald.Omega.Dispatcher.Domain
{
    /// <summary>
    /// Entities evolution table. Store evolution data of all entities in Omega.
    /// </summary>	
    public class EvolutionSQL : BaseEntitySQL
    {        
        /// <summary>
        /// Id of the entity stored
        /// </summary>
        public int EntityId { get; private set; }
		
		/// <summary>
		/// Entity type Entity FK.
		/// </summary>
		public virtual EntityTypeEnum EntityType { get; private set; }
		/// <summary>
		/// Action happens to register in evolution
		/// </summary>		
		public string Action { get; private set; }
		/// <summary>
		/// Date of the action happens
		/// </summary>
        public DateTime Date{ get; private set; }
		/// <summary>
		/// Where the action happens
		/// </summary>		
		public string Source { get; private set; }
		/// <summary>
		/// Notes stored for the action
		/// </summary>
		public string Notes { get; private set; }
        /// <summary>
        /// Previous status of the entity
        /// </summary>
        public string PreviousStatus { get; private set; }
        /// <summary>
        /// New status of the entity
        /// </summary>
        public string NewStatus { get; private set; }

        public virtual CountryDelegationSQL CountryDelegation { get; private set; }

        protected internal EvolutionSQL()
        {

        }

        public EvolutionSQL(int entityId, CountryDelegationSQL countryDelegation, EntityTypeEnum entityType, string action, DateTime date, string source, string notes, string previousStatus, string newStatus) : this()
        {
            EntityId = entityId;
            CountryDelegation = countryDelegation;
            EntityType = entityType;
            Action = action;
            Date = date;
            Source = source;
            Notes = notes;
            PreviousStatus = previousStatus;
            NewStatus = newStatus;
        }

        public void SetEntityId(int entityId)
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





using System;

namespace Ald.Omega.Dispatcher.Domain.Enums
{
    public class EntityTypeEnum
    {
        /// <summary>
		/// Campaign Entity
		/// </summary>
        public static EntityTypeEnum Campaign = new EntityTypeEnum("Campaign", 1);
        /// <summary>
        /// Order entity
        /// </summary>
        public static EntityTypeEnum Order = new EntityTypeEnum("Order", 2);
        /// <summary>
        /// Images Entity
        /// </summary>
        public static EntityTypeEnum Image = new EntityTypeEnum("Image", 3);
        /// <summary>
        /// Country delegation Entity
        /// </summary>
        public static EntityTypeEnum CountryDelegation = new EntityTypeEnum("CountryDelegation", 4);
        /// <summary>
        /// Order header Entity
        /// </summary>
        public static EntityTypeEnum OrderHeader = new EntityTypeEnum("OrderHeader", 5);
        /// <summary>
        /// Campaign Group Entity
        /// </summary>
        public static EntityTypeEnum CampaignGroup = new EntityTypeEnum("CampaignGroup", 6);
        /// <summary>
        /// Transaction Batch Entity
        /// </summary>
        public static EntityTypeEnum TransactionsBatch = new EntityTypeEnum("TransactionsBatch", 7);
        /// <summary>
        /// Transaction Entity
        /// </summary>
        public static EntityTypeEnum Transaction = new EntityTypeEnum("Transaction", 8);
        /// <summary>
        /// Settlements Report Entity
        /// </summary>
        public static EntityTypeEnum SettlementsReport = new EntityTypeEnum("SettlementsReport", 9);
        /// <summary>
        /// Campaign Ofer entity
        /// </summary>
        public static EntityTypeEnum CampaignOffer = new EntityTypeEnum("CampaignOffer", 10);
        /// <summary>
        /// Batch Campaign entity
        /// </summary>
        public static EntityTypeEnum BatchCampaign = new EntityTypeEnum("BatchCampaign", 11);
        /// <summary>
        /// Reservation entity
        /// </summary>
        public static EntityTypeEnum Reservation = new EntityTypeEnum("Reservation", 12);

        /// <summary>
        /// Description of the entity
        /// </summary>
        public string Description { get; internal set; }
        /// <summary>
        /// Code of the entity
        /// </summary>
        public int Code { get; internal set; }       

        protected EntityTypeEnum()
        {
        }

        public EntityTypeEnum(string description, int code):this()
        {
            Description = description;
            Code = code;
        }

        /// <summary>
		/// To create new EntityTypeEnum
		/// </summary>
		/// <param name="code"></param>
		/// <returns></returns>
		public static EntityTypeEnum New(int code)
        {
            switch (code)
            {
                case 1: return Campaign;
                case 2: return Order;
                case 3: return Image;
                case 4: return CountryDelegation;
                case 5: return OrderHeader;
                case 6: return CampaignGroup;
                case 7: return TransactionsBatch;
                case 8: return Transaction;
                case 9: return SettlementsReport;
                case 10: return CampaignOffer;
                case 11: return BatchCampaign;
                case 12: return Reservation;
                default: throw new NotImplementedException();
            }
        }
        public override string ToString()
        {
            return Description;
        }
        public override bool Equals(object obj)
        {
            if (!(obj is EntityTypeEnum other))
                return false;

            if (ReferenceEquals(this, other))
                return true;

            if (GetRealType() != other.GetRealType())
                return false;

            if (Code == 0 || other.Code == 0)
                return false;

            return Code == other.Code;
        }

        public static bool operator ==(EntityTypeEnum a, EntityTypeEnum b)
        {
            if (a is null && b is null)
                return true;

            if (a is null || b is null)
                return false;

            return a.Equals(b);
        }

        public static bool operator !=(EntityTypeEnum a, EntityTypeEnum b)
        {
            return !(a == b);
        }

        public override int GetHashCode()
        {
            return (GetRealType().ToString() + Code).GetHashCode();
        }

        private Type GetRealType()
        {
            Type type = GetType();

            if (type.ToString().Contains("Castle.Proxies."))
                return type.BaseType;

            return type;
        }
    }
}
