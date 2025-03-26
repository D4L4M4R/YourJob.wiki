Tengo en c# lo siguiente:


namespace RepositorySQLServer
{
    public partial class SQLContext
	{
		class MarketplaceDelegationEntityTypeConfiguration : IEntityTypeConfiguration<MarketplaceDelegationSQL>
		{
			public void Configure(EntityTypeBuilder<MarketplaceDelegationSQL> builder)
			{
				builder.ToTable("MarketplaceDelegation");
				builder.HasKey(o => o.Id);

				builder.Property(b => b.Name).IsRequired();
				builder.Property(b => b.ApiUrl).IsRequired();					
                builder.Property(b => b.LogoUrl).IsRequired()
					.HasDefaultValue("https://www.aldautomotive.es/Portals/spain/ald_automotive_logo.png");
                builder.Property("CarMarketplaceId")
					.IsRequired()
					.HasDefaultValue(1);

				builder.Property(b => b.RecomendedBrowseNodes)
					.IsRequired()
					.HasDefaultValue("15143778031");

				builder.HasMany(b => b.CarMarketplaceFieldTypeRestriction)
					.WithOne()
					.IsRequired()
					.HasPrincipalKey(p => p.Id)
					.OnDelete(DeleteBehavior.Cascade);

				builder.HasIndex("CarMarketplaceId")
					.HasDatabaseName("IX_MarketplaceDelegation_CarMarketplaceId");				

			}
		}
	}
}


namespace RepositorySQLServer
{
    public partial class SQLContext
    {
        class CarMarketplaceFieldTypeRestrictionConfiguration : IEntityTypeConfiguration<CarMarketplaceFieldTypeRestrictionSQL>
        {
            public void Configure(EntityTypeBuilder<CarMarketplaceFieldTypeRestrictionSQL> builder)
            {
                builder.ToTable("CarMarketplaceFieldTypeRestriction");

                builder.HasKey(o => o.Id);

                builder.Property(b => b.Required)
                       .HasDefaultValue(true)
                       .IsRequired(true);

                builder.HasKey("MarketplaceDelegationId", "FieldTypeRestriction")
                       .HasName("PK_CarMarketplaceFieldTypeRestriction");

                builder.HasOne(x => x.FieldTypeRestriction)
                       .WithOne()
                       .IsRequired()
                       .HasForeignKey("FieldTypeRestriction")
                       .HasPrincipalKey<FieldTypeRestrictionEnum>(p => p.Code)
                       .OnDelete(DeleteBehavior.Cascade);
            }
        }
    }
}


using System;

namespace Ald.Omega.Dispatcher.Domain.Enums
{
    public class FieldTypeRestrictionEnum
    {
        public static FieldTypeRestrictionEnum Valor1 = new FieldTypeRestrictionEnum("Valor1", 1);
        public static FieldTypeRestrictionEnum Valor2 = new FieldTypeRestrictionEnum("Valor2", 2);
        public static FieldTypeRestrictionEnum Valor3 = new FieldTypeRestrictionEnum("Valor3", 3);

        /// <summary>
        /// Description of the entity
        /// </summary>
        public string Description { get; internal set; }
        /// <summary>
        /// Code of the entity
        /// </summary>
        public int Code { get; internal set; }

        protected FieldTypeRestrictionEnum()
        {
        }

        public FieldTypeRestrictionEnum(string description, int code) : this()
        {
            Description = description;
            Code = code;
        }

        /// <summary>
		/// To create new FieldTypeRestrictionEnum
		/// </summary>
		/// <param name="code"></param>
		/// <returns></returns>
		public static FieldTypeRestrictionEnum New(int code)
        {
            switch (code)
            {
                case 1: return Valor1;
                case 2: return Valor2;
                case 3: return Valor3;
                default: throw new NotImplementedException();
            }
        }

        public override string ToString()
        {
            return Description;
        }
        public override bool Equals(object obj)
        {
            if (!(obj is FieldTypeRestrictionEnum other))
                return false;

            if (ReferenceEquals(this, other))
                return true;

            if (GetRealType() != other.GetRealType())
                return false;

            if (Code == 0 || other.Code == 0)
                return false;

            return Code == other.Code;
        }

        public static bool operator ==(FieldTypeRestrictionEnum a, FieldTypeRestrictionEnum b)
        {
            if (a is null && b is null)
                return true;

            if (a is null || b is null)
                return false;

            return a.Equals(b);
        }

        public static bool operator !=(FieldTypeRestrictionEnum a, FieldTypeRestrictionEnum b)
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

Que son 3 entidades que quiero mapear en BD.

Esta es la entidad MarketplaceDelegationSQL:

using Microsoft.EntityFrameworkCore.Query.Internal;
using Omega.Business.Extensions;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations.Schema;

namespace Ald.Omega.Dispatcher.Domain
{
    /// <summary>
    /// Market place delegation Table
    /// </summary>	
    public class MarketplaceDelegationSQL : BaseEntitySQL, IEncryptationOnlyDecrypt
	{
		internal MarketplaceDelegationSQL()
        {

        }

        public MarketplaceDelegationSQL(string name, string apiUrl, string marketplaceId, string logoUrl, string recomendedBrowseNodes = null, List<CarMarketplaceFieldTypeRestrictionSQL> carMarketplaceFieldTypeRestriction = null) :this()
		{
			Name = name;
			ApiUrl = apiUrl;
            LogoUrl = logoUrl;
            RecomendedBrowseNodes = recomendedBrowseNodes;
			MarketplaceId = marketplaceId;
            CarMarketplaceFieldTypeRestriction = carMarketplaceFieldTypeRestriction;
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

		public virtual List<CarMarketplaceFieldTypeRestrictionSQL> CarMarketplaceFieldTypeRestriction { get; private set; }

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
        public string MarketplaceId {  get; internal set; }
	
		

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
    }
}


Esta es la entidad CarMarketplaceFieldTypeRestrictionSQL:

using Ald.Omega.Dispatcher.Domain.Enums;

namespace Ald.Omega.Dispatcher.Domain
{
    public class CarMarketplaceFieldTypeRestrictionSQL : BaseEntitySQL
    {
        public bool Required { get; internal set; }

        /// <summary>
		/// Email Type Restriction Entity FK
		/// </summary>		
		public virtual FieldTypeRestrictionEnum FieldTypeRestriction { get; set; }

        internal CarMarketplaceFieldTypeRestrictionSQL()
        {

        }
        public CarMarketplaceFieldTypeRestrictionSQL(bool required)
        {
            Required = required;
        }
    }
}


Esta es la configuración de la tabla MarketplaceDelegation:

using Ald.Omega.Dispatcher.Domain;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

namespace RepositorySQLServer
{
    public partial class SQLContext
	{
		class MarketplaceDelegationEntityTypeConfiguration : IEntityTypeConfiguration<MarketplaceDelegationSQL>
		{
			public void Configure(EntityTypeBuilder<MarketplaceDelegationSQL> builder)
			{
				builder.ToTable("MarketplaceDelegation");
				builder.HasKey(o => o.Id);

				builder.Property(b => b.Name).IsRequired();
				builder.Property(b => b.ApiUrl).IsRequired();					
                builder.Property(b => b.LogoUrl).IsRequired()
					.HasDefaultValue("https://www.aldautomotive.es/Portals/spain/ald_automotive_logo.png");
                builder.Property("CarMarketplaceId")
					.IsRequired()
					.HasDefaultValue(1);

				builder.Property(b => b.RecomendedBrowseNodes)
					.IsRequired()
					.HasDefaultValue("15143778031");

				builder.HasMany(b => b.CarMarketplaceFieldTypeRestriction)
					.WithOne()
					.IsRequired()
					.HasPrincipalKey(p => p.Id)
					.OnDelete(DeleteBehavior.Cascade);

				builder.HasIndex("CarMarketplaceId")
					.HasDatabaseName("IX_MarketplaceDelegation_CarMarketplaceId");				

			}
		}
	}
}

Esta es la configuración de la tabla CarMarketplaceFieldTypeRestriction:

using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

namespace RepositorySQLServer
{
    public partial class SQLContext
    {
        class CarMarketplaceFieldTypeRestrictionConfiguration : IEntityTypeConfiguration<CarMarketplaceFieldTypeRestrictionSQL>
        {
            public void Configure(EntityTypeBuilder<CarMarketplaceFieldTypeRestrictionSQL> builder)
            {
                builder.ToTable("CarMarketplaceFieldTypeRestriction");

                builder.HasKey(o => o.Id);

                builder.Property(b => b.Required)
                       .HasDefaultValue(true)
                       .IsRequired(true);

                builder.HasKey("MarketplaceDelegationId", "FieldTypeRestriction")
                       .HasName("PK_CarMarketplaceFieldTypeRestriction");

                builder.HasOne(x => x.FieldTypeRestriction)
                       .WithOne()
                       .IsRequired()
                       .HasForeignKey("FieldTypeRestriction")
                       .HasPrincipalKey<FieldTypeRestrictionEnum>(p => p.Code)
                       .OnDelete(DeleteBehavior.Cascade);
            }
        }
    }
}

Esta es la configuración de las tablas general:

using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
using Infrastructure.Exceptions;
using Microsoft.Azure.Cosmos;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.ChangeTracking;
using Microsoft.EntityFrameworkCore.Metadata.Internal;
using RepositorySQLServer.Migrations;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;


namespace RepositorySQLServer
{
#pragma warning disable
    public partial class SQLContext : DbContext
    {

        private static readonly Type[] EnumerationTypes = {
            typeof(EntityTypeEnum),
            typeof(RequestTypeEnum),
            typeof(ChangeStockReasonEnum),
            typeof(EmailTypeEnum),
            typeof(ViewTypeEnum),
            typeof(ReservationStatusEnum),
            typeof(FieldTypeRestrictionEnum)
        };

        private string _connectionString = string.Empty;
        public SQLContext(string conectionString) : this(new DbContextOptionsBuilder<SQLContext>().UseSqlServer(conectionString).Options)
        {

        }
        public SQLContext(DbContextOptions<SQLContext> options) : base(options)
        {

        }
        public DbSet<PlasmaLogSQL> PlasmaLogs { get; set; }
        public DbSet<CampaignSQL> Campaigns { get; set; }
        public DbSet<CampaignParentSQL> CampaignParents { get; set; }
        public DbSet<CampaignRemovedSQL> CampaignsRemoved { get; set; }
        public DbSet<StockCampaignSQL> StockCampaigns { get; set; }
        public DbSet<OrderSQL> Orders { get; set; }
        public DbSet<OrderAmazonInfoSQL> OrdersAmazonInfo { get; set; }
        public DbSet<OrderHeaderSQL> OrderHeaders { get; set; }
        public DbSet<OwnerSQL> Owners { get; set; }
        public DbSet<CountrySQL> Countries { get; set; }
        public DbSet<MarketplaceDelegationSQL> MarketplaceDelegations { get; set; }
        public DbSet<CarMarketplaceSQL> CarMarketplaces { get; set; }
        public DbSet<CountryDelegationSQL> CountryDelegations { get; set; }
        public DbSet<EvolutionSQL> EntitiesEvolutions { get; set; }
        public DbSet<SubmissionSQL> Submissions { get; set; }
        public DbSet<SubmissionOrderSQL> SubmissionOrders { get; set; }
        public DbSet<RequestSQL> Requests { get; set; }
        public DbSet<ImageSQL> Image { get; set; }
        public DbSet<StockCampaingLog> StockCampaingLog { get; set; }
        public DbSet<ServiceBusMessageSQL> ServiceBusMessages { get; set; }
        public DbSet<CampaignGroupSQL> CampaignGroup { get; set; }
        public DbSet<CarSQL> Car { get; set; }
        public DbSet<SubmissionCampaignGroupSQL> SubmissionCampaignGroupSQL { get; set; }
        public DbSet<TransactionSQL> TransactionSQL { get; set; }
        public DbSet<TransactionsBatchSQL> TransactionsBatchSQL { get; set; }
        public DbSet<PricingGroupSQL> PricingGroupSQL { get; set; }
        public DbSet<EmailSQL> Email { get; set; }
        public DbSet<EmailTemplateConfigSQL> EmailTemplateConfig { get; set; }
        public DbSet<LwAProfileSQL> LwAProfile { get; set; }
        public DbSet<SettlementsReportSQL> SettlementsReport { get; set; }
        public DbSet<SettlementsReportLineSQL> SettlementRerportLine { get; set; }
        public DbSet<AmzMkSettlementsReportSQL> AmzMkSettlementsReports { get; set; }
        public DbSet<AmzMkSettlementsReportLineSQL> AmzMkSettlementsReportLine { get; set; }
        public DbSet<OrderRefundSQL> OrderRefund { get; set; }
        public DbSet<CampaignOfferSQL> CampaignOffer { get; set; }
        public DbSet<SubmissionCampaignOfferSQL> SubmissionCampaignOffer { get; set; }
        public DbSet<PricingOfferSQL> PricingOffer { get; set; }
        public DbSet<ChangeStockReasonEnum> UpdateStockReasonCode { get; set; }
        public DbSet<BatchCampaignSQL> BatchCampaign { get; set; }
        public DbSet<BatchSQL> Batch { get; set; }
        public DbSet<CampaignParentCountryDelegationSQL> CampaignParentCountryDelegation { get; set; }
        public DbSet<CampaignGroupCountryDelegationSQL> CampaignGroupCountryDelegation { get; set; }
        public DbSet<Reservation> Reservations { get; set; }


        //VIEWS
        public DbSet<ViewReporting> vw_reporting { get; set; }
        public DbSet<EvolutionExtendedSQL> EntitiesEvolutionExtended { get; set; }
        public DbSet<AmzMKSettlemetsReportViewSQL> AmzMKSettlemetsReportView { get; set; }
        public DbSet<AmzPaySettlemetsReportViewSQL> AmzPaySettlemetsReportView { get; set; }

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {

            modelBuilder.ApplyConfiguration(new CampaignEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new CampaignGroupEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new PricingGroupEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new PricingOfferEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new CampaignOfferEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new CarMarketplaceEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new MarketplaceDelegationEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new OwnerEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new CountryEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new OrderEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new OrderAmazonInfoEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new OrderFactInfoEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new OrderContractInfoEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new OrderPartnerInfoEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new LwAProfileEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new OrderPartnerCustomAttributesEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new OrderReturnInfoEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new OrderRefundsEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new EmailEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new ServiceBusMessageEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new EvolutionEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new RequestEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new OrderHeaderEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new CustomerEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new CarEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new CampaignParentEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new SubmissionEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new SubmissionCampaignGroupEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new SubmissionOrderEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new BatchEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new BatchCampaignEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new ViewTypeEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new ImageEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new StockCampaignEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new StockCampaignLogEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new SubmissionCampaignOfferEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new CountryDelegationEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new CountryDelegationEmailEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new EmailTemplateEntityTypeConfituration());
            modelBuilder.ApplyConfiguration(new CampaignParentCountryDelegationEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new CampaignGroupCountryDelegationEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new ReservationEntityTypeConfiguration());
            modelBuilder.ApplyConfiguration(new CarMarketplaceFieldTypeRestrictionConfiguration());
            
            //.net core 6 -> dbQuery to -> dbSet, HasNoKey required
            modelBuilder.Entity<ViewReporting>().HasNoKey();
            modelBuilder.Entity<EvolutionExtendedSQL>().HasNoKey();
            modelBuilder.Entity<AmzMKSettlemetsReportViewSQL>().HasNoKey();
            modelBuilder.Entity<AmzPaySettlemetsReportViewSQL>().HasNoKey();

            modelBuilder.Entity<StockCampaingLog>()
                .Property("Code")
                .HasDefaultValue(ChangeStockReasonEnum.CampaignUpdate.Code);


            modelBuilder.Entity<EntityTypeEnum>(x =>
            {
                x.ToTable("EntityType").HasKey(p => p.Code);
                x.Property(p => p.Code).HasColumnName("Code");
                x.Property(p => p.Description).HasColumnName("Description");
            });
            modelBuilder.Entity<RequestTypeEnum>(x =>
            {
                x.ToTable("RequestType").HasKey(p => p.Code);
                x.Property(p => p.Code).HasColumnName("Code");
                x.Property(p => p.Description).HasColumnName("Description");
            });

            modelBuilder.Entity<TransactionType>(x =>
            {
                x.ToTable("TransactionType").HasKey(p => p.Code);
                x.Property(p => p.Code).HasColumnName("Code");
                x.Property(p => p.Description).HasColumnName("Description");
            });

            modelBuilder.Entity<ChangeStockReasonEnum>(x =>
            {
                x.ToTable("UpdateStockReasonCode").HasKey(p => p.Code);
                x.Property(p => p.Code).HasColumnName("Code");
                x.Property(p => p.Description).HasColumnName("Description");
            });

            modelBuilder.Entity<ChangeStockReasonEnum>().HasData(
               ChangeStockReasonEnum.CampaignUpdate,
               ChangeStockReasonEnum.NewOrder,
               ChangeStockReasonEnum.OrderCancelation,
               ChangeStockReasonEnum.NewReservation,
               ChangeStockReasonEnum.ReservationCancellation,
               ChangeStockReasonEnum.Other
               );

            modelBuilder.Entity<FieldTypeRestrictionEnum>().HasData(
               FieldTypeRestrictionEnum.Valor1,
               FieldTypeRestrictionEnum.Valor2,
               FieldTypeRestrictionEnum.Valor3
               );

            modelBuilder.Entity<RequestTypeEnum>().HasData(
                RequestTypeEnum.CampaignReactivation,
                RequestTypeEnum.CancelOrder,
                RequestTypeEnum.ChangeCampaignStatus,
                RequestTypeEnum.ChangeOrderStatus,
                RequestTypeEnum.ChangePrice,
                RequestTypeEnum.ChangeStockCancelOrder,
                RequestTypeEnum.ChangeStockDecrease,
                RequestTypeEnum.ChangeStockIncrease,
                RequestTypeEnum.ChangeStockNewOrder,
                RequestTypeEnum.CancelCampaign,
                RequestTypeEnum.DeleteGroup,
                RequestTypeEnum.ModifyCampaign,
                RequestTypeEnum.OrderAdjustments,
                RequestTypeEnum.SubmitCampaign,
                RequestTypeEnum.SubmitCampaignOffer,
                RequestTypeEnum.SubmitCancelCampaignOffer,
                RequestTypeEnum.UpdateImages,
                RequestTypeEnum.UpdateDates,
                RequestTypeEnum.CampaignCloseOperation,
                RequestTypeEnum.ChangeStockNewReservation,
                RequestTypeEnum.ChangeStockCancelReservation);

            modelBuilder.Entity<EntityTypeEnum>().HasData(
                EntityTypeEnum.Campaign,
                EntityTypeEnum.Order,
                EntityTypeEnum.Image,
                EntityTypeEnum.CountryDelegation,
                EntityTypeEnum.OrderHeader,
                EntityTypeEnum.CampaignGroup,
                EntityTypeEnum.TransactionsBatch,
                EntityTypeEnum.Transaction,
                EntityTypeEnum.SettlementsReport,
                EntityTypeEnum.CampaignOffer,
                EntityTypeEnum.BatchCampaign,
                EntityTypeEnum.Reservation
                );

            modelBuilder.Entity<ViewTypeEnum>().HasData(
                ViewTypeEnum.FrontAngle,
                ViewTypeEnum.FullFront,
                ViewTypeEnum.FullBack,
                ViewTypeEnum.SideProfile,
                ViewTypeEnum.DashboardPhoto,
                ViewTypeEnum.FrontSeats,
                ViewTypeEnum.RearSeats,
                ViewTypeEnum.BootOpen,
                ViewTypeEnum.SpecialFeature,
                ViewTypeEnum.Other,
                ViewTypeEnum.CustomizedBuyerImage,
                ViewTypeEnum.EnergyEfficiencyImage,
                ViewTypeEnum.ProductEfficiencyImage
                );

            modelBuilder.Entity<ReservationStatusEnum>().HasData(
                ReservationStatusEnum.Active,
                ReservationStatusEnum.Confirmed,
                ReservationStatusEnum.Cancelled);


            modelBuilder.Entity<EmailTypeEnum>(x =>
            {
                x.ToTable("EmailType").HasKey(p => p.Code);
                x.Property(p => p.Code).HasColumnName("Code");
                x.Property(p => p.Description).HasColumnName("Description");
            });

            modelBuilder.Entity<ViewTypeEnum>(x =>
            {
                x.ToTable("ViewType").HasKey(p => p.Code);
                x.Property(p => p.Code).HasColumnName("Code");
                x.Property(p => p.Description).HasColumnName("Description");
            });

            modelBuilder.Entity<ReservationStatusEnum>(x =>
            {
                x.ToTable("ReservationStatus").HasKey(r => r.Code);
                x.Property(r => r.Code).HasColumnName("Code");
                x.Property(r => r.Description)
                    .HasColumnName("Description")
                    .HasMaxLength(100)
                    .IsRequired();
            });

            modelBuilder.Entity<FieldTypeRestrictionEnum>(x =>
            {
                x.ToTable("FieldTypeRestriction").HasKey(p => p.Code);
                x.Property(p => p.Code).HasColumnName("Code");
                x.Property(r => r.Description)
                    .HasColumnName("Description");
            });

            modelBuilder.Entity<TransactionsBatchSQL>()
                .Property(b => b.Status)
                .HasDefaultValue("Created");

            modelBuilder.Entity<TransactionSQL>()
                .Property(b => b.Status)
                .HasDefaultValue("Created");

            modelBuilder.Entity<TransactionSQL>()
                .Property(b => b.NumberAttempts)
                .HasDefaultValue(0);

            modelBuilder.Entity<TransactionSQL>()
                .Property(b => b.SoftDeclineEmailSent)
                .HasDefaultValue(false);

            modelBuilder.Entity<TransactionSQL>()
                .Property(b => b.HardDeclineEmailSent)
                .HasDefaultValue(false);

            modelBuilder.Entity<TransactionSQL>()
                .Property<int>("TransactionTypeId")
                .IsRequired();

            modelBuilder.Entity<TransactionSQL>()
                .HasIndex("TransactionTypeId")
                .HasName("IX_Transaction_TransactionTypeId")
                .IsUnique(false);

            modelBuilder.Entity<TransactionSQL>()
                .HasOne(b => b.TransactionType)
                .WithMany()
                .HasPrincipalKey(tt => tt.Code)
                .HasForeignKey("TransactionTypeId")
                .HasConstraintName("FK_Transaction_TransactionType_TransactionTypeId")
                .OnDelete(DeleteBehavior.Cascade);

            modelBuilder.Entity<TransactionType>().HasData(
               TransactionType.Authorization,
               TransactionType.AuthorizationAndCapture,
               TransactionType.Capture,
               TransactionType.Refund
               );

            modelBuilder.Entity<EmailTypeEnum>().HasData(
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
                );
        }
        private static readonly SemaphoreSlim _updateCampaignModification = new SemaphoreSlim(1, 1);
        public override int SaveChanges()
        {
            EnumerationAsUnchanged();
            int result = 0;
            var campaignList = ProcessModificationDataThroughRequests();
            if (campaignList?.Any() ?? false)
            {
                try
                {
                    //To protect when the modification date is being modified
                    _updateCampaignModification.Wait();
                    var campaignsToModify = Campaigns.Where(p => campaignList.Contains(p.Id)).ToList();
                    if (campaignsToModify?.Any() ?? false)
                    {
                        foreach (var c in campaignsToModify)
                        {
                            if (DateTime.UtcNow.Subtract(c.ModificationDate).TotalSeconds > 60)
                            {
                                c.ModificationDate = DateTime.UtcNow;
                            }
                        }
                    }
                    var saved = false;
                    int counter = 5;
                    while (!saved && counter >= 0)
                    {
                        try
                        {
                            result = base.SaveChanges();
                            saved = true;
                        }
                        catch (DbUpdateConcurrencyException ex)
                        {
                            ManageConcurrencyException(ex);
                        }
                        finally
                        {
                            counter--;
                        }
                    }
                }
                catch
                {
                    throw;
                }
                finally
                {
                    _updateCampaignModification.Release();
                }
            }
            else
            {
                var saved = false;
                int counter = 5;
                while (!saved && counter >= 0)
                {
                    try
                    {
                        result = base.SaveChanges();
                        saved = true;
                    }
                    catch (DbUpdateConcurrencyException ex)
                    {
                        ManageConcurrencyException(ex);
                    }
                    finally
                    {
                        counter--;
                    }
                }
            }
            return result;
        }

        public override async Task<int> SaveChangesAsync(CancellationToken cancellationToken = default)
        {
            EnumerationAsUnchanged();
            int result = 0;
            var campaignList = ProcessModificationDataThroughRequests();
            if (campaignList?.Any() ?? false)
            {

                var campaignsToModify = Campaigns.Where(p => campaignList.Contains(p.Id)).ToList();
                if (campaignsToModify?.Any() ?? false)
                {
                    foreach (var c in campaignsToModify)
                    {
                        if (DateTime.UtcNow.Subtract(c.ModificationDate).TotalSeconds > 60)
                        {
                            c.ModificationDate = DateTime.UtcNow;
                        }
                    }
                }
                var saved = false;
                var counter = 5;
                while (!saved && counter >= 0)
                {
                    try
                    {
                        result = await base.SaveChangesAsync(cancellationToken);
                        saved = true;
                    }
                    catch (DbUpdateConcurrencyException ex)
                    {
                        ManageConcurrencyException(ex);
                    }
                    finally
                    {
                        counter--;
                    }

                }

            }
            else
            {
                var saved = false;
                var counter = 5;
                while (!saved && counter >= 0)
                {
                    try
                    {
                        result = await base.SaveChangesAsync(cancellationToken);
                        saved = true;
                    }
                    catch (DbUpdateConcurrencyException ex)
                    {
                        ManageConcurrencyException(ex);
                    }
                    finally
                    {
                        counter--;
                    }
                }
            }
            return result;
        }
        /// <summary>
        /// Catch DbUpdateConcurrencyException during SaveChanges.
        /// Use DbUpdateConcurrencyException.Entries to prepare a new set of changes for the affected entities.
        /// Refresh the original values of the concurrency token to reflect the current values in the database.
        /// Retry the process until no conflicts occur.
        /// </summary>
        /// <param name="ex"></param>
        /// <exception cref="NotSupportedException"></exception>
        private void ManageConcurrencyException(DbUpdateConcurrencyException ex)
        {
            foreach (var entry in ex.Entries)
            {
                if (entry.Entity is CampaignSQL)
                {
                    ManageCampaignConcurrencyError(entry);
                }
                else if (entry.Entity is CampaignGroupSQL)
                {
                    ManageCampaignGroupConcurrencyError(entry);
                }
                else if (entry.Entity is StockCampaignSQL)
                {
                    ManageStockCampaignConcurrencyError(entry);
                }
                else if (entry.Entity is OrderSQL)
                {
                    ManageOrderConcurrencyError(entry);
                }
                else if (entry.Entity is ImageSQL)
                {
                    ManageGenericConcurrencyError(entry);
                }
                else if (entry.Entity is RequestSQL)
                {
                    ManageGenericConcurrencyError(entry);
                }
                else
                {
                    throw new ConflictException(
                        $"Concurrence Conflict storing information for {entry.Metadata.Name}");
                }
            }
        }
        private void ManageGenericConcurrencyError(EntityEntry entry)
        {
            var databaseValues = entry.GetDatabaseValues();
            if (databaseValues != null)
            {
                // Refresh original values to bypass next concurrency check
                entry.OriginalValues.SetValues(databaseValues);
            }
        }
        private void ManageOrderConcurrencyError(EntityEntry entry)
        {
            var proposedValues = entry.CurrentValues;
            var databaseValues = entry.GetDatabaseValues();


            var orderStatusProperty = proposedValues.Properties.Where(p => p.Name == nameof(OrderSQL.OrderStatus)).FirstOrDefault();
            if (orderStatusProperty != null)
            {
                var proposedValue = (string)proposedValues[orderStatusProperty];
                var originalValue = (string)entry.OriginalValues[orderStatusProperty];
                //New entries has no information
                if (databaseValues != null)
                {
                    var databaseValue = (string)databaseValues[orderStatusProperty];

                    if (databaseValue != originalValue)
                    {
                        throw new ConflictException($"Change order status can't be done expected status in database {databaseValue}, managing {originalValue} to set {proposedValue}");
                    }
                }
            }
            // Refresh original values to bypass next concurrency check
            if (databaseValues != null)
                entry.OriginalValues.SetValues(databaseValues);
        }

        /// <summary>
        /// Current stock 1 -> I pretend to increase -> 2
        /// In the meanwhile, some process change the stock to 0, I'm trying to set 2 -> the error is correct and this action should be thrown again
        /// </summary>
        /// <param name="entry"></param>
        private void ManageStockCampaignConcurrencyError(EntityEntry entry)
        {
            var proposedValues = entry.CurrentValues;
            var databaseValues = entry.GetDatabaseValues();


            var countryStockProperty = proposedValues.Properties.Where(p => p.Name == nameof(StockCampaignSQL.StockCountryQuantity)).FirstOrDefault();
            var stockProperty = proposedValues.Properties.Where(p => p.Name == nameof(StockCampaignSQL.StockQuantity)).FirstOrDefault();
            if (stockProperty != null)
            {
                var proposedValue = (int)proposedValues[stockProperty];
                var originalValue = (int)entry.OriginalValues[stockProperty];
                //New entries has no information
                if (databaseValues != null)
                {
                    var databaseValue = (int)databaseValues[stockProperty];

                    if (databaseValue != originalValue)
                    {
                        throw new ConflictException($"Campaign stock management can't be done expected stock in database {databaseValue}, managing {originalValue} to set {proposedValue}");
                    }
                }
            }
            if (countryStockProperty != null)
            {
                var proposedValue = (int?)proposedValues[countryStockProperty];
                var originalValue = (int?)entry.OriginalValues[countryStockProperty];
                //New entries has no information
                if (databaseValues != null)
                {
                    var databaseValue = (int?)databaseValues[countryStockProperty];

                    if (databaseValue.HasValue && originalValue.HasValue && databaseValue.Value != originalValue.Value)
                    {
                        //Campaign stock management can't be done expected stock in database 2, managing 1 to set 2
                        //Solution -> increase 1, in database already 2, so set 3
                        throw new ConflictException($"Campaign stock management can't be done expected country stock in database {databaseValue}, managing {originalValue} to set {proposedValue}");
                    }
                }
            }
            // Refresh original values to bypass next concurrency check
            if (databaseValues != null)
                entry.OriginalValues.SetValues(databaseValues);
        }

        private static void ManageCampaignGroupConcurrencyError(EntityEntry entry)
        {
            //The ones trying to update
            var currentValues = entry.CurrentValues;
            var originalValues = entry.OriginalValues;
            var databaseValues = entry.GetDatabaseValues();


            var originalSold = (bool)originalValues["Sold"];
            var databaseSold = (bool)databaseValues["Sold"];
            var currentSold = (bool)currentValues["Sold"];

            //Already sold and I didn't know
            if (originalSold == false && databaseSold == true)
            {
                //entry.CurrentValues["Sold"] = databaseSold;
                throw new ConflictException($"Changing sold concurrency error. DataBase value {databaseSold}, original value in entry {originalSold}. setting {currentSold}");
            }
            // Refresh original values to bypass next concurrency check
            if (databaseValues != null)
                entry.OriginalValues.SetValues(databaseValues);
        }

        private static void ManageCampaignConcurrencyError(EntityEntry entry)
        {
            var proposedValues = entry.CurrentValues;
            var databaseValues = entry.GetDatabaseValues();
            var originalValues = entry.OriginalValues;

            foreach (var property in proposedValues.Properties)
            {
                if (property.Name == nameof(CampaignSQL.ModificationDate))
                {
                    var proposedValueDateTime = (DateTime?)proposedValues[property];
                    //New entries has no information
                    if (databaseValues != null)
                    {
                        var databaseValueDateTime = (DateTime?)databaseValues[property];
                        if (proposedValueDateTime.HasValue && databaseValueDateTime.HasValue && (proposedValueDateTime.Value != databaseValueDateTime.Value))
                        {
                            proposedValues[property] = proposedValueDateTime.Value > databaseValueDateTime.Value ? proposedValueDateTime.Value : databaseValueDateTime.Value;
                        }
                    }
                }
                else
                {
                    var proposedValue = proposedValues[property]?.ToString();
                    var originalValue = originalValues[property]?.ToString();
                    //New entries has no information
                    if (databaseValues != null)
                    {
                        var databaseValue = databaseValues[property]?.ToString();
                        //If database value is different than my original value
                        if ((originalValue == null && databaseValues != null) ||
                            (originalValue == null && databaseValues != null) ||
                            (originalValue != databaseValue)
                        )
                        {
                            //Original are different but I'm setting the same as the database
                            if (proposedValue != databaseValue)
                            {
                                throw new ConflictException($"Campaign modification can't be done - data {property.Name} - expected value in database {databaseValue ?? "-"}, original value {originalValue ?? "-"} to set {proposedValue ?? "-"}");
                            }
                        }
                    }
                }
            }
            // Refresh original values to bypass next concurrency check
            if (databaseValues != null)
                entry.OriginalValues.SetValues(databaseValues);
        }

        private List<int> ProcessModificationDataThroughRequests()
        {
            List<int> campaignList = new List<int>();
            //Check if the entity modified is the campaign
            //Update the modification date
            var selectedEntityList = ChangeTracker.Entries()
                                    .Where(x => x.Entity is CampaignSQL &&
                                    (x.State == EntityState.Added || x.State == EntityState.Modified));

            if (selectedEntityList?.Any() ?? false)
            {
                foreach (var entity in selectedEntityList)
                {
                    campaignList.Add(((CampaignSQL)entity.Entity).Id);
                }
            }

            var requests = ChangeTracker.Entries()
                                    .Where(x => x.Entity is RequestSQL &&
                                    (x.State == EntityState.Added)).ToList();
            if (requests?.Any() ?? false)
            {

                foreach (var request in requests)
                {
                    if ((request.Entity as RequestSQL).EntityType == EntityTypeEnum.Campaign)
                    {
                        if (int.TryParse((request.Entity as RequestSQL).EntityId, out var entityIdInt))
                        {
                            campaignList.Add(entityIdInt);
                        }
                    }
                }
                return campaignList;
            }
            return null;
        }


        private void EnumerationAsUnchanged()
        {
            IEnumerable<EntityEntry> enumerationEntries = ChangeTracker.Entries()
                .Where(x => EnumerationTypes.Contains(x.Entity.GetType()));

            foreach (EntityEntry enumerationEntry in enumerationEntries)
            {
                enumerationEntry.State = EntityState.Unchanged;
            }
        }
    }
}



La idea es: 
- Que en BD se creen las tablas MarketplaceDelegation, CarMarketplaceFieldTypeRestriction, FieldTypeRestriction
- FieldTypeRestriction cogerá los datos fijos del enumerado para que tanto en código como en BD vayan a la par y en código usar datos tipados
- En Entity Framework, sólo se podrá acceder a CarMarketplaceFieldTypeRestriction desde MarketplaceDelegation y a FieldTypeRestriction desde CarMarketplaceFieldTypeRestriction y no de derecha a izquierda


Al intentar crear la migración, algo debo tener mal porque me da este error:

Unable to create a 'DbContext' of type ''. The exception 'The property or navigation 'FieldTypeRestriction' cannot be added to the 'CarMarketplaceFieldTypeRestrictionSQL' type because a property or navigation with the same name already exists on the 'CarMarketplaceFieldTypeRestrictionSQL' type.' was thrown while attempting to create an instance. For the different patterns supported at design time, see https://go.microsoft.com/fwlink/?linkid=851728
