Algo en lo que me propones no está bien quiero que lo que te he pedido sea igual que, por ejemplo esto que ya está en producción y funciona.
Son 3 tablas: CountryDelegationEmail, EmailTemplateConfig y EmailType.
Desde CountryDelegationEmail hay navegación a EmailTemplateConfig y a EmailType pero no al revés.
Y en BD queda así:

![image](https://github.com/user-attachments/assets/289443f7-0130-4b60-a7c0-a2866cdfbdb3)


Estas son las clases que harán referencia a las tablas en BD:


public class EmailTemplateConfigSQL : BaseEntitySQL
{
	internal EmailTemplateConfigSQL()
	{
	}

	public EmailTemplateConfigSQL(CountrySQL country, string templateName, int templateId, int code, string toMail = "", string cCMail = "", string cCOMail = "", string toName = "", string blobStorage = "",  string variables = "", string subject = "", bool enable = true) : this()
	{
		Country = country;
		TemplateId = templateId;
		TemplateName = templateName;
		ToMail = toMail;
		CCMail = cCMail;
		CCOMail = cCOMail;
		ToName = toName;
		BlobStorage = blobStorage;
		Code = code;
		Variables = variables;
		Subject = subject;
		Enable = enable;
	}
					

	/// Id of the template in mailjet
	/// </summary>		
	public int TemplateId { get; internal set; }
    /// Name of the template in mailjet
    /// </summary>		
    public string TemplateName { get; internal set; }
    /// <summary>
    /// To email
    /// </summary>				
    public string ToMail { get; internal set; }
	/// <summary>
	/// Copy
	/// </summary>				
	public string CCMail { get; internal set; }
	/// <summary>
	/// Hidden copy
	/// </summary>				
	public string CCOMail { get; internal set; }        

    /// <summary>
    /// To name
    /// </summary>				
    public string ToName { get; internal set; }
	/// <summary>
	/// Route of the blobstorage if we send attached files
	/// </summary>				
	public string BlobStorage { get; internal set; }
	/// <summary>
	/// Locale of the template
	/// </summary>
	[NotMapped]
	public string Locale { 
		get 
		{ 
			return Country?.Locale;
		} 
	}
	/// <summary>
	/// Email type code FK
	/// </summary>				
	public int Code { get; internal set; }
	/// <summary>
	/// The JSON with variables to substitute into the template
	/// </summary>
	public string Variables { get; internal set; }	
	/// <summary>
	/// Country Delegation Email entity FK
	/// </summary>
	public virtual CountryDelegationEmailSQL CountryDelegationEmail { get; set; }
	/// <summary>
	/// Email Type Entity FK
	/// </summary>		
	public virtual EmailTypeEnum EmailType { get; set; }
	/// <summary>
	/// Country
	/// </summary>
	public virtual CountrySQL Country { get; set; }

	/// <summary>
	/// Subject of the template
	/// </summary>				
	public string Subject { get; internal set; }

	/// <summary>
	/// Set if the template is enabled
	/// </summary>
	public bool Enable { get; internal set; }

	/// <summary>
	/// sets CountryDelegationEmail
	/// </summary>
	/// <param name="countryDelegationEmail"></param>
	public void SetCountryDelegationEmail(CountryDelegationEmailSQL countryDelegationEmail)
	{
		CountryDelegationEmail = countryDelegationEmail;
	}

	/// <summary>
	/// Update values of template
	/// </summary>
	/// <param name="value"></param>
	/// <param name="code"></param>
	/// <param name="toMail"></param>
	/// <param name="ccMail"></param>
	/// <param name="ccoMail"></param>
	/// <param name="toName"></param>
	/// <param name="blobStorage"></param>
	/// <param name="variables"></param>
	/// <param name="subject"></param>
	/// <param name="enable"></param>
    public void SetValues(int templateId, string templateName, int code, string toMail, string cCMail, string cCOMail, string toName, string blobStorage, string variables, string subject, bool enable)
    {
		TemplateId = templateId;
		TemplateName = templateName;
		ToMail = toMail;
		CCMail = cCMail;
		CCOMail = cCOMail;
		ToName = toName;
		BlobStorage = blobStorage;
		Code = code;
		Variables = variables;
		Subject = subject;
		Enable = enable;
	}
}


namespace Ald.Omega.Dispatcher.Domain
{
    /// <summary>
    /// Country delegation Email TAble
    /// </summary>	
    public class CountryDelegationEmailSQL: IEncryptationOnlyDecrypt
	{
		private CountryDelegationEmailSQL()
		{
			_emailTemplateConfig = new List<EmailTemplateConfigSQL>();
		}

		public CountryDelegationEmailSQL(string mailFrom, string mailApiKey, string apiSecret, string countryContact = "", List<EmailTemplateConfigSQL> emailTemplateConfigSQLs =null) : this()
		{
			if (apiSecret == null)
			{
				throw new NullReferenceException("Api secret can't be null");
			}
			if (mailApiKey == null)
			{
				throw new NullReferenceException("Mail api key can't be null");
			}
			if (mailFrom == null)
			{
				throw new NullReferenceException("Mail from can't be null");
			}
			MailFrom = mailFrom;
			MailApiKey = mailApiKey;
			ApiSecret = apiSecret;
			CountryContact = countryContact;
			if (emailTemplateConfigSQLs != null)
			{
				_emailTemplateConfig.AddRange(emailTemplateConfigSQLs);
			}
		}

		public void SetEmailTemplates(List<EmailTemplateConfigSQL> emailTemplateConfigSQLs)
		{
			_emailTemplateConfig.Clear();
			_emailTemplateConfig.AddRange(emailTemplateConfigSQLs);
		}

		public void AddEmailTemplates(EmailTemplateConfigSQL emailTemplateConfigSQL)
		{
			_emailTemplateConfig.Add(emailTemplateConfigSQL);
		}

		public void DeleteTemplates()
		{
			if (_emailTemplateConfig?.Any()??false)
			{
				_emailTemplateConfig.Clear();
			}
		}

		/// <summary>
		/// Id of the table. Must be the country delegation
		/// </summary>
		public int Id { get; internal set; }	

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
		/// <summary>
		/// Country delegation relationed table
		/// </summary>

		public virtual CountryDelegationSQL CountryDelegation { get; set; }

		public IReadOnlyCollection<EmailTemplateConfigSQL> EmailTemplateConfig => _emailTemplateConfig;

		private bool _decrypted;
		public bool Decrypted => _decrypted;

		/// <summary>
		/// List of email country data relationed
		/// </summary>
		public readonly List<EmailTemplateConfigSQL> _emailTemplateConfig;

		/// <summary>
		/// Decrypt sensible data
		/// </summary>
		/// <returns></returns>
		public object Decrypt()
		{
			if (!_decrypted)
			{
				this.ApiSecret = Encrypter.Decrytp(ApiSecret);
				this.MailApiKey = Encrypter.Decrytp(MailApiKey);
				_decrypted = true;
			}
			return this;
		}


		public void UpdateCountryDelegationEmail(string apiSecret, string countryContact, string mailApiKey, string mailFrom)
		{
			ApiSecret = apiSecret;
			CountryContact = countryContact;
			MailApiKey = mailApiKey;
			MailFrom = mailFrom;
		}
	}
}



namespace Ald.Omega.Dispatcher.Domain.Enums
{
    /// <summary>
    /// Email Types 
    /// </summary>
    public class EmailTypeEnum
    {
        /// <summary>
        /// Confirm order
        /// </summary>
        public static EmailTypeEnum ConfirmOrder = new EmailTypeEnum("ConfirmOrder", 1, MailTypes.ConfirmOrder);
        /// <summary>
        /// Reminder of an order
        /// </summary>
        public static EmailTypeEnum ReminderOrder = new EmailTypeEnum("ReminderOrder", 2, MailTypes.ReminderOrder);
        /// <summary>
        /// Request error
        /// </summary>
        public static EmailTypeEnum RequestError = new EmailTypeEnum("RequestError", 3, MailTypes.RequestError);
        /// <summary>
        /// CustomizationBuyerTemplate
        /// </summary>
        public static EmailTypeEnum CustomizationBuyerTemplate = new EmailTypeEnum("CustomizationBuyerTemplate", 4, MailTypes.CustomizationBuyerTemplate);
        /// <summary>
        /// Cancel order
        /// </summary>
        public static EmailTypeEnum CancelOrder = new EmailTypeEnum("CancelOrder", 5, MailTypes.CancelOrder);
        /// <summary>
        /// Order Report File
        /// </summary>
        public static EmailTypeEnum OrderReportFile = new EmailTypeEnum("OrderReportFile", 6, MailTypes.OrderReportFile);
        /// <summary>
        /// Test mail
        /// </summary>
        public static EmailTypeEnum TestMail = new EmailTypeEnum("TestMail", 7, MailTypes.TestMail);
        /// <summary>
        /// Wrong mails
        /// </summary>
        public static EmailTypeEnum WrongMails = new EmailTypeEnum("WrongMails", 8, MailTypes.WrongMails);
        /// <summary>
        /// Customer service report
        /// </summary>
        public static EmailTypeEnum CustomerServiceReport = new EmailTypeEnum("CustomerServiceReport", 9, MailTypes.CustomerServiceReport);
        /// <summary>
        /// Report deep dive
        /// </summary>
        public static EmailTypeEnum ReportDeepDive = new EmailTypeEnum("ReportDeepDive", 10, MailTypes.ReportDeepDive);
        /// <summary>
        /// Amazon Pay daily transactions
        /// </summary>
        public static EmailTypeEnum AmazonPayDailyTransactions = new EmailTypeEnum("AmazonPayDailyTransactions", 11, MailTypes.AmazonPayDailyTransactions);
        /// <summary>
        /// AmzPay next charge notification
        /// </summary>
        public static EmailTypeEnum AmzPayNextChargeNotification = new EmailTypeEnum("AmzPayNextChargeNotification", 12, MailTypes.AmzPayNextChargeNotification);
        /// <summary>
        /// AmzPay soft decline
        /// </summary>
        public static EmailTypeEnum AmzPaySoftDecline = new EmailTypeEnum("AmzPaySoftDecline", 13, MailTypes.AmzPaySoftDecline);
        /// <summary>
        /// AmzPay hard decline
        /// </summary>
        public static EmailTypeEnum AmzPayHardDecline = new EmailTypeEnum("AmzPayHardDecline", 14, MailTypes.AmzPayHardDecline);
        /// <summary>
        /// AmzPay internal communication
        /// </summary>
        public static EmailTypeEnum AmzPayInternalCommunication = new EmailTypeEnum("AmzPayInternalCommunication", 15, MailTypes.AmzPayInternalCommunication);
        /// <summary>
        /// AmzPay internal communication 2
        /// </summary>
        public static EmailTypeEnum AmzPayInternalCommunication2 = new EmailTypeEnum("AmzPayInternalCommunication2", 16, MailTypes.AmzPayInternalCommunication2);
        /// <summary>
        ///Customer feedback review
        /// </summary>
        public static EmailTypeEnum CustomerFeedbackReview = new EmailTypeEnum("CustomerFeedbackReview", 17, MailTypes.CustomerFeedbackReview);
        /// <summary>
        /// Log error email
        /// </summary>
        public static EmailTypeEnum LogErrorEmail = new EmailTypeEnum("LogErrorEmail", 18, MailTypes.LogErrorEmail);
        /// <summary>
        /// BatchResultEmail
        /// </summary>
        public static EmailTypeEnum BatchResultEmail = new EmailTypeEnum("BatchResultEmail", 19, MailTypes.BatchResultEmail);
        /// <summary>
        /// Booking
        /// </summary>
        public static EmailTypeEnum Booking = new EmailTypeEnum("Booking", 20, MailTypes.Booking);
        /// <summary>
        /// Booking extension
        /// </summary>
        public static EmailTypeEnum BookingExtension = new EmailTypeEnum("BookingExtension", 21, MailTypes.BookingExtension);
        /// <summary>
        /// Booking reduction
        /// </summary>
        public static EmailTypeEnum BookingReduction = new EmailTypeEnum("BookingReduction", 22, MailTypes.BookingReduction);
        /// <summary>
        /// ALDFlex orders report
        /// </summary>
        public static EmailTypeEnum ALDFlexOrdersReport = new EmailTypeEnum("ALDFlexOrdersReport", 23, MailTypes.ALDFlexOrdersReport);
        /// <summary>
        /// ALDFlex campaign report
        /// </summary>
        public static EmailTypeEnum ALDFlexCampaignReport = new EmailTypeEnum("ALDFlexCampaignReport", 24, MailTypes.ALDFlexCampaignReport);

        /// <summary>
        /// Mail Types enum
        /// </summary>
        [NotMapped]
        public MailTypes MailType { get; internal set; }
        /// <summary>
        /// Description of the entity
        /// </summary>
        public string Description { get; internal set; }
        /// <summary>
        /// Code of the entity
        /// </summary>
        public int Code { get; internal set; }

        protected EmailTypeEnum()
        {
        }
        private EmailTypeEnum(string description, int code, MailTypes mailType) :this()
        {
            Description = description;
            Code = code;
            MailType = mailType;
        }
        
        /// <summary>
        /// To create new EntityTypeEnum
        /// </summary>
        /// <param name="code"></param>
        /// <returns></returns>
        public static EmailTypeEnum New(int code)
        {
            switch (code)
            {
                case 1: return ConfirmOrder;
                case 2: return ReminderOrder;
                case 3: return RequestError;
                case 4: return CustomizationBuyerTemplate;
                case 5: return CancelOrder;
                case 6: return OrderReportFile;
                case 7: return TestMail;
                case 8: return WrongMails;
                case 9: return CustomerServiceReport;
                case 10: return ReportDeepDive;
                case 11: return AmazonPayDailyTransactions;
                case 12: return AmzPayNextChargeNotification;
                case 13: return AmzPaySoftDecline;
                case 14: return AmzPayHardDecline;
                case 15: return AmzPayInternalCommunication;
                case 16: return AmzPayInternalCommunication2;
                case 17: return CustomerFeedbackReview;
                case 18: return LogErrorEmail;
                case 19: return BatchResultEmail;
                case 20: return Booking;
                case 21: return BookingExtension;
                case 22: return BookingReduction;
                case 23: return ALDFlexOrdersReport;
                case 24: return ALDFlexCampaignReport;
                default: throw new NotImplementedException();
            }
        }

        /// <summary>
        /// To create new EntityTypeEnum
        /// </summary>
        /// <param name="description"></param>
        /// <returns></returns>
        public static EmailTypeEnum New(string description)
        {
            switch (description)
            {
                case "ConfirmOrder": return ConfirmOrder;
                case "ReminderOrder": return ReminderOrder;
                case "RequestError": return RequestError;
                case "CustomizationBuyerTemplate": return CustomizationBuyerTemplate;
                case "CancelOrder": return CancelOrder;
                case "OrderReportFile": return OrderReportFile;
                case "TestMail": return TestMail;
                case "WrongMails": return WrongMails;
                case "CustomerServiceReport": return CustomerServiceReport;
                case "ReportDeepDive": return ReportDeepDive;
                case "AmazonPayDailyTransactions": return AmazonPayDailyTransactions;
                case "AmzPayNextChargeNotification": return AmzPayNextChargeNotification;
                case "AmzPaySoftDecline": return AmzPaySoftDecline;
                case "AmzPayHardDecline": return AmzPayHardDecline;
                case "AmzPayInternalCommunication": return AmzPayInternalCommunication;
                case "AmzPayInternalCommunication2": return AmzPayInternalCommunication2;
                case "CustomerFeedbackReview": return CustomerFeedbackReview;
                case "LogErrorEmail": return LogErrorEmail;
                case "BatchResultEmail": return BatchResultEmail;
                case "Booking": return Booking;
                case "BookingExtension": return BookingExtension;
                case "BookingReduction": return BookingReduction;
                case "ALDFlexOrdersReport": return ALDFlexOrdersReport;
                case "ALDFlexCampaignReport": return ALDFlexCampaignReport;
                default: throw new NotImplementedException();
            }
        }

        public static List<EmailTypeEnum> GetEmailTypeList()
        {
            return new List<EmailTypeEnum>()
            {
                EmailTypeEnum.ConfirmOrder,
                EmailTypeEnum.ReminderOrder,
                EmailTypeEnum.RequestError,
                EmailTypeEnum.CustomizationBuyerTemplate,
                EmailTypeEnum.CancelOrder,
                EmailTypeEnum.OrderReportFile,
                EmailTypeEnum.TestMail,
                EmailTypeEnum.WrongMails,
                EmailTypeEnum.CustomerServiceReport,
                EmailTypeEnum.ReportDeepDive,
                EmailTypeEnum.AmazonPayDailyTransactions,
                EmailTypeEnum.AmzPayNextChargeNotification,
                EmailTypeEnum.AmzPaySoftDecline,
                EmailTypeEnum.AmzPayHardDecline,
                EmailTypeEnum.AmzPayInternalCommunication,
                EmailTypeEnum.AmzPayInternalCommunication2,
                EmailTypeEnum.CustomerFeedbackReview,
                EmailTypeEnum.LogErrorEmail,
                EmailTypeEnum.BatchResultEmail,
                EmailTypeEnum.Booking,
                EmailTypeEnum.BookingExtension,
                EmailTypeEnum.BookingReduction,
                EmailTypeEnum.ALDFlexOrdersReport,
                EmailTypeEnum.ALDFlexCampaignReport
            };            
        }

        public override string ToString()
        {
            return Description;
        }
        public override bool Equals(object obj)
        {
            if (!(obj is EmailTypeEnum other))
                return false;

            if (ReferenceEquals(this, other))
                return true;

            if (GetRealType() != other.GetRealType())
                return false;

            if (Code == 0 || other.Code == 0)
                return false;

            return Code == other.Code;
        }

        public static bool operator ==(EmailTypeEnum a, EmailTypeEnum b)
        {
            if (a is null && b is null)
                return true;

            if (a is null || b is null)
                return false;

            return a.Equals(b);
        }

        public static bool operator !=(EmailTypeEnum a, EmailTypeEnum b)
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



Estas son las configuraciones de las tablas:


namespace RepositorySQLServer
{
    public partial class SQLContext
	{
		class EmailTemplateEntityTypeConfituration : IEntityTypeConfiguration<EmailTemplateConfigSQL>
		{
			public void Configure(EntityTypeBuilder<EmailTemplateConfigSQL> builder)
			{
				builder.ToTable("EmailTemplateConfig");

				builder.HasKey(o => o.Id);

				builder.Property(p => p.ToMail)
					.HasMaxLength(5000);

				builder.Property(p => p.CCMail)
					.HasMaxLength(5000);

				builder.Property(p => p.CCOMail)
					.HasMaxLength(5000);

				builder.Property(p => p.BlobStorage)
					.HasMaxLength(5000);

				builder.Property(p => p.ToName)
					.HasMaxLength(100);

				builder.Property(p => p.Subject)
					.HasMaxLength(150);

				builder.Property(p => p.TemplateId)
					.IsRequired();

                builder.Property(p => p.TemplateName)
					.HasMaxLength(50);

                builder.Property(p => p.Code)					
					.IsRequired();

				builder.Property<int>("OwnerId")
					.IsRequired();

				builder.Property<int>("CountryId")
					.IsRequired();

				builder.Property<int>("CountryDelegationEmailId")
					.IsRequired();

				builder.Property(b => b.Enable)
					   .HasDefaultValue(true)
					   .IsRequired(true);

				builder.HasIndex(x => x.Code)
					.HasDatabaseName("IX_EmailTemplateConfig_Code")
					.IsUnique(false);

				builder.HasOne(x => x.EmailType)
					   .WithOne()
					   .HasForeignKey<EmailTemplateConfigSQL>(p => p.Code)
					   .HasPrincipalKey<EmailTypeEnum>(p => p.Code)
					   .HasConstraintName("FK_EmailTemplateConfig_EmailType_Code")
					   .OnDelete(DeleteBehavior.Cascade);
				


			}
		}
	}
}


namespace RepositorySQLServer
{
    public partial class SQLContext
	{
		class CountryDelegationEmailEntityTypeConfiguration : IEntityTypeConfiguration<CountryDelegationEmailSQL>
		{
			public void Configure(EntityTypeBuilder<CountryDelegationEmailSQL> builder)
			{
				builder.ToTable("CountryDelegationEmail");

				builder.HasKey(o => o.Id);

				builder.Property(p => p.MailFrom)
					.HasMaxLength(100)
					.IsRequired();

				builder.Property(p => p.MailApiKey)
					.HasMaxLength(100)
					.IsRequired();

				builder.Property(p => p.ApiSecret)
					.HasMaxLength(100)
					.IsRequired();

				builder.Property<int>("OwnerId")
					.IsRequired();

				builder.HasIndex("OwnerId", "Id")
					 .IsUnique();

				builder.HasMany(p => p.EmailTemplateConfig)
					.WithOne(b => b.CountryDelegationEmail)
					.HasPrincipalKey("OwnerId", "Id")
					.HasForeignKey("OwnerId", "CountryDelegationEmailId")
					.IsRequired()
					.OnDelete(DeleteBehavior.NoAction);

			}
		}
	}
}

Necesito que lo que te he pedido siga la misma premisa que esto pero con las tablas MarketplaceDelegation, CarMarketplaceFieldTypeRestriction y FieldTypeRestriction