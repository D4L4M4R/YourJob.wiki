using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
using Ald.Omega.Dispatcher.Domain.Interfaces;
using Ald.Omega.Dispatcher.Domain.Parameters;
using AutoFixture;
using AutoMapper;
using DocumentFormat.OpenXml.Wordprocessing;
using FluentAssertions;
using Infraestructure.Enums;
using Infrastructure.Exceptions;
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Moq;
using Omega.Business.Base.Enums;
using Omega.Business.Extensions;
using RepositorySQLServer;
using RepositorySQLServer.Repositories;
using RepositorySQLServer.Repositories.Interfaces;
using RepositorySQLServerTest.Factory;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using System.Runtime.Intrinsics.X86;
using System.Threading.Tasks;
using Xunit;
using static Infrastructure.InfrastructureConstants;
using ChangeStockReasonEnum = Ald.Omega.Dispatcher.Domain.Enums.ChangeStockReasonEnum;

namespace RepositorySQLServerTest
{
    [ExcludeFromCodeCoverage]
    public class CampaignRepositoryTest_L1
    {
        Mock<IMapper> mockMapper = null;
        IConfiguration configuration = null;
        Mock<IStockManager> stockManager = null;
        Mock<IReservationRepository> reservationRepository = null;

        public CampaignRepositoryTest_L1()
        {
            mockMapper = new Mock<IMapper>();
            configuration = new ConfigurationBuilder().Build();
            stockManager = new Mock<IStockManager>();
            reservationRepository = new Mock<IReservationRepository>();
        }

        private Mock<CampaignRepository> CreateCampaignRepository(Mock<IStockManager> stockManagerParam = null, int? newStockParam = 1, string sError = "")
        {
            

            Mock<CampaignRepository> campaignRepository = null;
            int newStock = newStockParam.Value;
            StockCampaingLog stockCampaingLog = new StockCampaingLog(new CampaignSQL() { Id = 1 }, 1, DateTime.Now, "1", Ald.Omega.Dispatcher.Domain.Enums.ChangeStockReasonEnum.NewOrder, "reason");
            Mock<IStockManager> stockManager = stockManagerParam ?? new Mock<IStockManager>(MockBehavior.Strict);

            Mock<IReservationRepository> reservationRepository = new Mock<IReservationRepository>();

            if (stockManagerParam == null)
            {
                stockManager.Setup(p => p.ManageStock(It.IsAny<SQLContext>(), It.IsAny<int>(),
                                It.IsAny<OperationEnum>(),
                                It.IsAny<int>(),
                                It.IsAny<bool>(),
                                It.IsAny<bool>(),
                                It.IsAny<string>(),
                                It.IsAny<StockOperationOrigin>(),
                                out newStock, out sError, out stockCampaingLog,
                                It.IsAny<string>(),
                                It.IsAny<Ald.Omega.Dispatcher.Domain.Enums.ChangeStockReasonEnum>(),
                                It.IsAny<string>()
                               )
                            ).Returns(true);
            }
            else
            {
                stockManager = stockManagerParam;
            }

            campaignRepository = new Mock<CampaignRepository>(configuration, mockMapper.Object, stockManager.Object, reservationRepository.Object)
            {
                CallBase = true
            };
            campaignRepository.Setup(x => x.ProcessCampaignInsertion(It.IsAny<CampaignData>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<List<int>>(), It.IsAny<SQLContext>(), It.IsAny<int>(), It.IsAny<string>())).Returns((new CampaignSQL { Id=1}, new Dictionary<string, List<int>>()));
            return campaignRepository;
        }
        private CampaignRepository CreateCampaignRepositoryRealSTOCK()
        {
            CampaignRepository campaignRepository = null;
            var realStockManager = new StockManager();
            campaignRepository = new CampaignRepository(configuration, mockMapper.Object, realStockManager, reservationRepository.Object);
            return campaignRepository;
        }


        [Fact]
        public void UpdateStock_ShouldAddRequestAndEvolutionReturnTrue_WithEverythingIsOk()
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;
            string ownerCountryCode = "ES";
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1,stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId);
            var campaignRepo = CreateCampaignRepository();
            var simplyCampaign = FillSimplyCampaign(stock, campaignGroupId, campaignParentId, countryDelegationId, campaignId, publicationStatus, campaignStatus, ownerCountryCode);

            //Act
            var result = campaignRepo.Object.UpdateStockWithContext(context, simplyCampaign, OperationEnum.Decrease, 1, ChangeStockReasonEnum.NewOrder, "", out var newStock, out var stockCampaignLog, out var stockWarning, "Me");

            context.SaveChanges();

            //Assert    
            simplyCampaign.AllowChangeData.Should().BeTrue();
            context.EntitiesEvolutions.Where(p => p.EntityId == campaignId).Count().Should().Be(1);
            context.Requests.Where(p => p.EntityId == campaignId.ToString()).Count().Should().Be(simplyCampaign.SimplyCampaignGroupCountryDelegations.Count(), "For each country delegation a request");
            result.Item1.Should().BeTrue();
        }

        [Fact]
        public void UpdateStock_ShouldReturnFalse_WithUpdateStockFalse()
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 1;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;
            string ownerCountryCode = "ES";
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId);

            int newStock = 0;
            string stockWarning = "";
            StockCampaingLog stockCampaignLog = new StockCampaingLog(new CampaignSQL() { Id = 1 }, 1, DateTime.Now, "1", ChangeStockReasonEnum.NewOrder, "reason");
            var stockManager = new Mock<IStockManager>(MockBehavior.Strict);
            stockManager.Setup(p => p.ManageStock(It.IsAny<SQLContext>(), It.IsAny<int>(),
                               It.IsAny<OperationEnum>(),
                               It.IsAny<int>(),
                               It.IsAny<bool>(),
                               It.IsAny<bool>(),
                               It.IsAny<string>(),
                               It.IsAny<StockOperationOrigin>(), 
                               out newStock, out stockWarning, out stockCampaignLog,
                               It.IsAny<string>(),
                               It.IsAny<ChangeStockReasonEnum>(),
                               It.IsAny<string>())
                           ).Returns(false);

            var campaignRepo = CreateCampaignRepository(stockManager);
            var simplyCampaign = FillSimplyCampaign(stock, campaignGroupId, campaignParentId, countryDelegationId, campaignId, publicationStatus, campaignStatus, ownerCountryCode);

            //Act
            var result = campaignRepo.Object.UpdateStockWithContext(context, simplyCampaign, OperationEnum.Decrease, 1, ChangeStockReasonEnum.NewOrder, "", out newStock, out stockCampaignLog, out stockWarning, "Me");
            //Assert    
            simplyCampaign.AllowChangeData.Should().BeTrue();
            result.Item1.Should().BeFalse();
        }
        [Theory]
        [InlineData(OperationEnum.Increase, 1, 1, 1, 2, true, true, "Campaign 1 - Before the stock operation Increase - 1, the stock was 1 and the stock through operations was 0")]
        [InlineData(OperationEnum.Decrease, 1, 1, 1, 0, true, false, null)]
        [InlineData(OperationEnum.Decrease, 1, 1, 0, -1, true, true, "Not enough stock")]
        [InlineData(OperationEnum.Increase, 1, 1, -1, 0, true, false, null)]
        public void UpdateStock_ShouldDecreaseTheStock_WithADecreaseOperationREAL(OperationEnum operation, int quantity, int initialStock, int currentStock, int expectedStock, bool expectedResult, bool withWarning, string warning)
        {
            //Arrange       
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 1;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;
            string ownerCountryCode = "ES";
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(initialStock, currentStock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId);

            var campaignRepo = CreateCampaignRepositoryRealSTOCK();
            var simplyCampaign = FillSimplyCampaign(currentStock, campaignGroupId, campaignParentId, countryDelegationId, campaignId, publicationStatus, campaignStatus, ownerCountryCode);

           

            if (withWarning)
            { 
                //Act
                Action act = () => campaignRepo.UpdateStockWithContext(context, simplyCampaign, operation, quantity, ChangeStockReasonEnum.NewOrder, "", out var newStock, out var stockCampaignLog, out var stockWarning, "Me");

                context.SaveChanges();
                //Assert    
                if (warning == "Not enough stock")
                {
                    act.Should().Throw<OutOfStockException>();
                }
                else
                {
                    act.Should().Throw<InitialStockException>();
                }
               

            }
            else
            {
                //Act
                var result = campaignRepo.UpdateStockWithContext(context, simplyCampaign, operation, quantity, ChangeStockReasonEnum.NewOrder, "", out var newStock, out var stockCampaignLog, out var stockWarning, "Me");

                context.SaveChanges();

                //Assert    
                simplyCampaign.AllowChangeData.Should().BeTrue();
                context.StockCampaigns.SingleOrDefault(p => p.Campaign.Id == campaignId).StockQuantity.Should().Be(expectedStock);
                context.StockCampaingLog.Where(p => p.Campaign.Id == campaignId).Count().Should().Be(1);

                stockCampaignLog.Should().NotBeNull();
                result.Item1.Should().Be(expectedResult);
            }            
        }



        [Fact]
        public async Task CloseOperation_ShouldWorks_WithCorrectData()
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId);
            var campaignRepo = CreateCampaignRepository();

            var campaign = GetSimplyCampaignSQLFromContext(context,campaignId);

            //Act
            var warning = await campaignRepo.Object.CloseOperationWithEvolutionWithContext(context, campaign,"", "", false);

            //Assert    
            context.CampaignGroup.SingleOrDefault(p => p.Id == campaignGroupId).Sold.Should().BeTrue();
            context.EntitiesEvolutions.Where(p => p.EntityId == campaignGroupId).Count().Should().Be(2, "A request for the group was created");
            context.Requests.Where(p => p.EntityId == campaignId.ToString() && !p.Status).Count().Should().Be(1, "For each country delegation a request");
            warning.Item3.Should().BeTrue();
            warning.Item1.Should().BeEmpty();
        }

		[Fact]
		public void CloseOperation_WithSoldWithError_ShouldResetSoldValue()
		{
            //Arrange
            var autofixture = new Fixture();
            autofixture.Inject(1);
			int countryDelegationId = autofixture.Create<int>();
			int campaignId = autofixture.Create<int>();
            string marketplaceID = "LDA";
			var publicationStatus = CampaignMarketplaceStatus.Published;
			var campaignStatus = CampaignStatus.Created;
			using var context = new SQLContext(CreateOptions());
			context.Database.OpenConnection();
			context.Database.EnsureCreated();
			(new InitDatabaseObjectMother(context)).InitCampaignMarketplaceSpain(1, stock:1, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: autofixture.Create<int>(), campaignParentId: autofixture.Create<int>(), marketplaceId: marketplaceID, countryCode:"ES");
			var campaignRepo = CreateCampaignRepository();

            var campaignGCDRepo = new Mock<CampaignGroupCountryDelegationRepository>(this.configuration,null);

			var campaign = GetSimplyCampaignSQLFromContext(context, campaignId);
            var cd = context.CampaignGroupCountryDelegation.Where(p => p.CountryDelegation.Id == countryDelegationId).Single();
            cd.SellWithError("test error");
            context.SaveChanges();

			//Act
			campaignGCDRepo.Object.UpdateSoldWithErrorWithRequest_WithContext(context, campaign, marketplaceID);

			//Assert    
			cd = context.CampaignGroupCountryDelegation.Where(p => p.CountryDelegation.Id == countryDelegationId).Single();
            cd.SoldWithError.Should().BeFalse();
		}

        
        private SimplyCampaignSQL GetSimplyCampaignSQLFromContext(SQLContext context, int id)
        {
            var qResult = context.Campaigns
                .AsQueryable();
                qResult = qResult.Where(p => p.Id == id);

			var _fixture = new Fixture();
			_fixture = new Fixture();
			_fixture.Inject<int>(1);
			_fixture.Inject<string>("-");
			_fixture.Inject<bool?>(null);

			return qResult.Select(p => new SimplyCampaignSQL()
            {
                CampaignGroupId = p.CampaignGroup.Id,
                CampaignParentId = p.CampaignGroup.Car.CampaignParent.Id,
                Sold = p.CampaignGroup.Sold,
                PlateNumber = p.CampaignGroup.PlateNumber,
                Draft = p.Draft,
                Id = p.Id,
                OmegaId = p.OmegaId,
                CampaignCountryId = p.CampaignCountryId,
                OwnerCountryCode = p.Country.Owner.CountryCode,
                OwnerSubscription = p.Country.Owner.Subscription,
                CountryCountryCode = p.Country.CountryCode,
                SimplyCampaignGroupCountryDelegations = (p.CampaignGroup.CampaignGroupCountryDelegation.Select(cg => new SimplyCampaignSQL.SimplyCampaignGroupCountryDelegation()
                {
                    PublicationStatus = cg.PublicationStatus,
                    MarketplaceType = cg.CountryDelegation.MarketplaceDelegation.CarMarketplace.MarketplaceType,
                    CountryDelegationId = cg.CountryDelegation.Id
                })),
                StockQuantity = p.StockCampaign.StockQuantity,
                ValidationStatus = p.ValidationStatus
            }).SingleOrDefault();
        }
        [Fact]
        public async Task CloseOperation_ShouldReturnWarningAndFalse_WithAlreadySold()
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, sold:true, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId);
            var campaignRepo = CreateCampaignRepository();

            var campaign = GetSimplyCampaignSQLFromContext(context, campaignId);

            //Act
            var warning = await campaignRepo.Object.CloseOperationWithEvolutionWithContext(context, campaign, "", "", false);
            await context.SaveChangesAsync();
            //Assert    
            context.CampaignGroup.SingleOrDefault(p => p.Id == campaignGroupId).Sold.Should().BeTrue();
            warning.Item3.Should().BeFalse();
            warning.Item1.Should().NotBeNullOrEmpty();
        }
        [Fact]
        public async Task CloseOperation_ShouldReturnWarningAndFalse_WithCampaignNoPublished()
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Cancelled;
            var campaignStatus = CampaignStatus.Created;
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId);
            var campaignRepo = CreateCampaignRepository();

            var campaign =  GetSimplyCampaignSQLFromContext(context, campaignId);
            //Act
            var warning = await campaignRepo.Object.CloseOperationWithEvolutionWithContext(context, campaign, "", "", false);
            await context.SaveChangesAsync();


			//Assert    
			context.CampaignGroup.SingleOrDefault(p => p.Id == campaignGroupId).Sold.Should().BeFalse();
			warning.Item3.Should().BeFalse("Because is cancelled");
            warning.Item1.Should().NotBeEmpty();
        }

        [Fact]
        public void ProcessSubmission_ShouldWorks_WithCorrectData()
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var requestType = RequestTypeEnum.SubmitCampaign;
            var feedType = EnumFeedType.FeedCampaign.ToString();
            int submissionId = 99999;
            var publicationStatus = CampaignMarketplaceStatus.PublishingPendingToProcess;
            var campaignStatus = CampaignStatus.Created;
            
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpainWithSubmission(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId,submissionId : submissionId,feedType: feedType, requestType : requestType.Code);
            var campaignRepo = CreateCampaignRepository();

            ProcessSubmissionData processSubmissionData = FillProcessSubmissionData(countryDelegationId, feedType, submissionId, FeedStatus.ProcessedOK, CampaignMarketplaceStatus.Published);
            //Act
            campaignRepo.Object.ProcessSubmissionWithContext(context, processSubmissionData, ActionEvolution.CreateCampaignFeed, "Source", countryDelegationId, out var batchUpdate, out bool entitiesModified);

            //Assert  
            entitiesModified.Should().BeTrue();
            batchUpdate.Should().BeEmpty();

            var submission = context.Submissions.Single(p => p.Id == submissionId);
            submission.FeedProcessingStatus.Should().Be(processSubmissionData.Status.ToString());
            submission.ValidItems.Should().Be(processSubmissionData.ValidItems);


            var cgcd = context.CampaignGroupCountryDelegation.SingleOrDefault(p => p.CampaignGroup.Id == campaignGroupId && p.CountryDelegation.Id == countryDelegationId);
            var cgsubmission = context.SubmissionCampaignGroupSQL.SingleOrDefault(p => p.CampaignGroup.Id == campaignGroupId && p.Submission.Id == submissionId && p.Submission.CountryDelegation.Id == countryDelegationId);

            var data = processSubmissionData.CampaignGroups.FirstOrDefault().CampaignGroupCountryDelegation.FirstOrDefault();
            cgcd.PublicationStatus.Should().Be(data.PublicationStatus);
            cgcd.PublicationDate.Should().Be(data.PublicationDate);
            cgcd.CancelPublicationDate.Should().Be(data.CancelPublicationDate);
            cgcd.PublicationErrorDetail.Should().Be(data.PublicationErrorDetail);

            cgsubmission.Status.Should().Be(data.PublicationStatus);
            cgsubmission.ErrorDetail.Should().Be(data.SubmissionError);

            context.EntitiesEvolutions.Where(p => p.EntityId == campaignGroupId).Count().Should().Be(1, "Different status, evolution created");
        }

        [Fact]
        public void ProcessSubmission_ShouldWorks_WithParentInfo()
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var requestType = RequestTypeEnum.SubmitCampaign;
            var feedType = EnumFeedType.FeedCampaign.ToString();
            int submissionId = 99999;
            var publicationStatus = CampaignMarketplaceStatus.PublishingPendingToProcess;
            var campaignStatus = CampaignStatus.Created;
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpainWithSubmission(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: 1, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, submissionId: submissionId, feedType: feedType, requestType: requestType.Code);
            var campaignRepo = CreateCampaignRepository();

            ProcessSubmissionData processSubmissionData = FillProcessSubmissionData(countryDelegationId, feedType, submissionId, FeedStatus.ProcessedOK, CampaignMarketplaceStatus.Published);
            processSubmissionData.CampaignParents = new List<CampaignGroupSubmission.CampaignParentSubmission>()
            {
                new CampaignGroupSubmission.CampaignParentSubmission()
                {
                    Id = campaignParentId,
                    SKU = "SKU",
                    CampaignParentCountryDelegation = new List<CampaignGroupFeeds.CountryDelegationFeed>()
                    {
                        new CampaignGroupFeeds.CountryDelegationFeed()
                        {
                            CountryDelegationId = countryDelegationId,                            
                            MarketplaceId = "Mock",
                            //New status
                            PublicationStatus = CampaignMarketplaceStatus.Cancelled.ToString(),
                            //New Publication Date
                            PublicationDate = DateTime.Now,
                            //New Cancelation Date
                            CancelPublicationDate = DateTime.Now,
                            PublicationErrorDetail = "-"
                        }
                    }
                }
            };

            //Act
            campaignRepo.Object.ProcessSubmissionWithContext(context, processSubmissionData, ActionEvolution.CreateCampaignFeed, "Source", countryDelegationId, out var batchUpdate, out bool entitiesModified);

            //Assert  
            entitiesModified.Should().BeTrue();
            batchUpdate.Should().BeEmpty();

            var cpcd = context.CampaignParentCountryDelegation.SingleOrDefault(p => p.CampaignParent.Id == campaignParentId && p.CountryDelegation.Id == countryDelegationId);

            var data = processSubmissionData.CampaignParents.FirstOrDefault().CampaignParentCountryDelegation.FirstOrDefault();
            cpcd.PublicationStatus.Should().Be(data.PublicationStatus);
            cpcd.PublicationDate.Should().Be(data.PublicationDate);
            cpcd.PublicationErrorDetail.Should().Be(data.PublicationErrorDetail);

            context.EntitiesEvolutions.Where(p => p.EntityId == campaignGroupId).Count().Should().Be(1, "Different status, evolution created");
        }

        [Fact]
        public void ProcessSubmission_ShouldHaveEntitiesModifiedFalse_WithNoGroupsNoParents()
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var requestType = RequestTypeEnum.SubmitCampaign;
            var feedType = EnumFeedType.FeedCampaign.ToString();
            int submissionId = 99999;
            var publicationStatus = CampaignMarketplaceStatus.PublishingPendingToProcess;
            var campaignStatus = CampaignStatus.Created;
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpainWithSubmission(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: 1, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, submissionId: submissionId, feedType: feedType, requestType: requestType.Code);
            var campaignRepo = CreateCampaignRepository();

            ProcessSubmissionData processSubmissionData = FillProcessSubmissionData(countryDelegationId, feedType, submissionId, FeedStatus.ProcessedOK, CampaignMarketplaceStatus.Published);

            processSubmissionData.CampaignGroups = null;
            processSubmissionData.CampaignParents = null;

            //Act
            campaignRepo.Object.ProcessSubmissionWithContext(context, processSubmissionData, ActionEvolution.CreateCampaignFeed, "Source", countryDelegationId, out var batchUpdate, out bool entitiesModified);

            //Assert    
            entitiesModified.Should().BeFalse();
            var submission = context.Submissions.Single(p => p.Id == submissionId);
            submission.FeedProcessingStatus.Should().Be(FeedStatus.ProcessedKO.ToString(),"It couldn't be processed");
        }
        [Fact]
        public void ProcessSubmission_ShouldThrowAnException_WithNoSubmissionInDatabase()
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var requestType = RequestTypeEnum.SubmitCampaign;
            var feedType = EnumFeedType.FeedCampaign.ToString();
            int submissionId = 99999;
            var publicationStatus = CampaignMarketplaceStatus.PublishingPendingToProcess;
            var campaignStatus = CampaignStatus.Created;
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpainWithSubmission(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: 1, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, submissionId: submissionId, feedType: feedType, requestType: requestType.Code);
            var campaignRepo = CreateCampaignRepository();

            int submissionIdToFail = 12341564;
            ProcessSubmissionData processSubmissionData = FillProcessSubmissionData(countryDelegationId, feedType, submissionIdToFail, FeedStatus.ProcessedOK, CampaignMarketplaceStatus.Published);
            //Act
            Action act = () => campaignRepo.Object.ProcessSubmissionWithContext(context, processSubmissionData, ActionEvolution.CreateCampaignFeed, "Source", countryDelegationId, out var batchUpdate, out bool entitiesModified);

            //Assert    
            act.Should().Throw<Exception>();
        }

        //[Fact]
        //public void ModifyCampaign_WithData_ShouldWork()
        //{
        //    //ARRANGE                       
        //    string source = "TEST";
        //    string notes = "NOTES";
        //    int stock = 1;
        //    int campaignGroupId = 1;
        //    int campaignParentId = 1;
        //    int countryDelegationId = 1;            
        //    int campaignId = 789987;
        //    var publicationStatus = CampaignMarketplaceStatus.Published;
        //    var campaignStatus = CampaignStatus.Created;

        //    using var context = new SQLContext(CreateOptions());
        //    {
        //        context.Database.OpenConnection();
        //        context.Database.EnsureCreated();
        //        (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId);
        //        var campaignRepo = CreateCampaignRepository();
        //        var campaign = context.Campaigns.First();
        //        //ACT
        //        campaignRepo.Object.ModifiCampaignWithContext(campaign, source, notes, context);
        //    }
        //}

        [Fact]
        public void AddWithEvolutionContext_WithData_ShouldWork()
        {
            //ARRANGE
            string countrySource = "ES";
            bool groupExists = false;
            int ownerId = 5;            
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;

            using var context = new SQLContext(CreateOptions());
            {
                var countryId = 1;
                context.Database.OpenConnection();
                context.Database.EnsureCreated();
              
                (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId,ownerId: 5, countryId: countryId);
                var campaignRepo = CreateCampaignRepository();
                var campaign = CampaignFactory.FullCampaignData();
                var cd = context.CountryDelegations.SingleOrDefault(p => p.Id == countryDelegationId);

                //ACT
                var result = campaignRepo.Object.AddWithEvolutionContext(campaign, countrySource, groupExists, context, ownerId);

                //ASSERT
                result.Item1.Should().BeOfType<CampaignSQL>();
                result.Item1.Id.Should().BeGreaterThan(0);                
            }
        }

        [Fact]
        public void AddWithEvolutionContext_WrongData_ShouldTrowEx()
        {
            int countryId = 5;
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;

            using var context = new SQLContext(CreateOptions());
            {
                context.Database.OpenConnection();
                context.Database.EnsureCreated();
                (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, countryId: countryId);
                var campaignRepo = CreateCampaignRepository();
                var campaign = CampaignFactory.FullCampaign();
                var cd = context.CountryDelegations.SingleOrDefault(p => p.Id == countryDelegationId);
                campaign.SetCampaignGroup(CampaignGroupFactory.NewCreateCampaingGroupSQL("Created", cd));
                campaign.SetCountry(context.Countries.SingleOrDefault(p => campaignGroupId == countryId));

                Action act = () => campaign.CampaignGroup.AddCountryDelegation(null, null, null);
                //Assert    
                act.Should().Throw<Exception>();
            }
        }

        [Fact]
        public void UpdatePricingGroupsWithEvolution_WithData_ShouldWork()
        {
            //ARRANGE
            List<PricingGroupSQL> pricingGroups = new List<PricingGroupSQL>() { new PricingGroupSQL("1234", 20000)             
            };
            FinanceModes financeMode = default;            
            int stock = 1;
            int countryId = 5;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;

            using var context = new SQLContext(CreateOptions());
            {
                context.Database.OpenConnection();
                context.Database.EnsureCreated();
                (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, countryId: countryId);
                var campaignRepo = CreateCampaignRepository();
                var campaign = CampaignFactory.FullCampaign();
                var cd = context.CountryDelegations.SingleOrDefault(p => p.Id == countryDelegationId);
                campaign.SetCampaignGroup(CampaignGroupFactory.NewCreateCampaingGroupSQL("Created", cd));
                campaign.SetCountry(context.Countries.SingleOrDefault(p => campaignGroupId == countryId));

                var numberPricings = context.CampaignGroup.Where(p=>p.Id == campaignGroupId).Select(p=> p.PricingGroups.Count(t=>t.FinanceMode== financeMode)).Single();

                //ACT
                campaignRepo.Object.UpdatePricingGroupsWithEvolutionContext(pricingGroups, campaignGroupId, campaignId, financeMode,"ES", context);

                //Assert    
                var numberPricingsAfter = context.CampaignGroup.Where(p => p.Id == campaignGroupId).Select(p => p.PricingGroups.Count(t => t.FinanceMode == financeMode)).Single();

                numberPricingsAfter.Should().NotBe(numberPricings);
            }
        }

        [Fact]
        public void UpdatePricingGroupsWithEvolution_WithNullData_ShouldThrowException()
        {
            //ARRANGE
            List<PricingGroupSQL> pricingGroups = null;
            FinanceModes financeMode = default;
            string source = null;
            string notes = null;
            int stock = 1;
            int countryId = 5;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;

            using var context = new SQLContext(CreateOptions());
            {
                context.Database.OpenConnection();
                context.Database.EnsureCreated();
                (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, countryId: countryId);
                var campaignRepo = CreateCampaignRepository();
                var campaign = CampaignFactory.FullCampaign();
                var cd = context.CountryDelegations.SingleOrDefault(p => p.Id == countryDelegationId);
                campaign.SetCampaignGroup(CampaignGroupFactory.NewCreateCampaingGroupSQL("Created", cd));
                campaign.SetCountry(context.Countries.SingleOrDefault(p => campaignGroupId == countryId));

                //ACT
                Action act = () => campaignRepo.Object.UpdatePricingGroupsWithEvolutionContext(pricingGroups, campaignGroupId, campaignId, financeMode,"ES", context, source, notes);

                //Assert    
                act.Should().Throw<Exception>();
            }
        }

        [Fact]
        public void UncheckSold_WithData_ShouldWork()
        {
            //ARRANGE
            bool sold = true;
            int stock = 1;
            int countryId = 5;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;

            using var context = new SQLContext(CreateOptions());
            {
                context.Database.OpenConnection();
                context.Database.EnsureCreated();
                (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, sold, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, countryId: countryId);
                var campaignRepo = CreateCampaignRepository();

                //ACT
                var result = campaignRepo.Object.UncheckCampingGroupSoldWithContext(campaignGroupId,context);

                //Assert    
                var soldResult = context.CampaignGroup.Where(p => p.Id == campaignGroupId).Select(p => p.Sold).Single();

                soldResult.Should().Be(false);
            }
        }

        [Fact]
        public void UpdateCampaignValidationStatusWithEvolution_WithData_ShouldWork()
        {
            //ARRANGE            
            string source = "OmegaAPI";
            string notes = "";
            int stock = 1;
            int countryId = 5;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;
            ActionEvolution action = ActionEvolution.StartProcessingImages;
            string statusFrom = null;
            string statusTo = "Created";

            using var context = new SQLContext(CreateOptions());
            {
                context.Database.OpenConnection();
                context.Database.EnsureCreated();
                (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, countryId: countryId);
                var campaignRepo = CreateCampaignRepository();
                var campaign = CampaignFactory.FullCampaignImagesData();
                var cd = context.CountryDelegations.SingleOrDefault(p => p.Id == countryDelegationId);
                campaign.Id = campaignId;
				
				//ACT
				campaignRepo.Object.UpdateCampaignFromProcessImagesWithEvolutionContext(campaign, source, notes, action, statusFrom, statusTo, context);

                //Assert    
                
            }
        }

        [Fact]
        public void UpdateCampaignValidationStatusWithEvolution_WithCreatedStatus_ShouldWork()
        {
            //ARRANGE            
            string source = "OmegaAPI";
            string notes = "";
            int stock = 1;
            int countryId = 5;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;
            ActionEvolution action = ActionEvolution.StartProcessingImages;
            string statusFrom = null;
            string statusTo = "Created";

            using var context = new SQLContext(CreateOptions());
            {
                context.Database.OpenConnection();
                context.Database.EnsureCreated();
                (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, countryId: countryId);
                var campaignRepo = CreateCampaignRepository();
                var campaign = CampaignFactory.FullCampaignImagesData();
                var cd = context.CountryDelegations.SingleOrDefault(p => p.Id == countryDelegationId);
                campaign.Id = campaignId;                
                                
                //ACT
                campaignRepo.Object.UpdateCampaignFromProcessImagesWithEvolutionContext(campaign, source, notes, action, statusFrom, statusTo, context);

                //Assert    

            }
        }        

        [Fact]
        public void UpdateCampaignValidationStatusWithEvolution_WithoutElements_ShouldThrowEx()
        {
            //ARRANGE            
            string source = null;
            string notes = null;
            int stock = 1;
            int countryId = 5;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;
            ActionEvolution action = null;
            string statusFrom = null;
            string statusTo = null;

            using var context = new SQLContext(CreateOptions());
            {
                context.Database.OpenConnection();
                context.Database.EnsureCreated();
                (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, countryId: countryId);
                var campaignRepo = CreateCampaignRepository();
                var campaign = CampaignFactory.FullCampaignImagesData();
                var cd = context.CountryDelegations.SingleOrDefault(p => p.Id == countryDelegationId);

                //ACT
                Action act = () => campaignRepo.Object.UpdateCampaignFromProcessImagesWithEvolutionContext(campaign, source, notes, action, statusFrom, statusTo, context);

                //Assert    
                act.Should().Throw<Exception>();
            }
        }

        [Fact]
        public void PatchDraftWithContext_WithData_ShouldWork()
        {
            //ARRANGE                        
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            int countryId = 5;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;                        
            List<int> batchUpdate = new List<int>();

            using var context = new SQLContext(CreateOptions());
            {
                context.Database.OpenConnection();
                context.Database.EnsureCreated();
                (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, countryId: countryId);
                var campaignRepo = CreateCampaignRepository();
                List<CampaignSQL> campaign = new List<CampaignSQL>() { CampaignFactory.FullCampaign() };
                campaign.First().Id = campaignId;
                var cd = context.CountryDelegations.SingleOrDefault(p => p.Id == countryDelegationId);
                campaign.First().SetCampaignGroup(CampaignGroupFactory.NewCreateCampaingGroupSQL("Created", cd));
                campaign.First().SetCountry(context.Countries.SingleOrDefault(p => campaignGroupId == countryId));

                //ACT
                campaignRepo.Object.PatchDraftWithContext(campaign, context);

                //Assert    
                
            }
        }

        [Fact]
        public void PatchDraftWithContext_WithDataGenerateRequest_ShouldWork()
        {
            //ARRANGE                        
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int countryId = 5;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;
            List<int> batchUpdate = new List<int>();

            using var context = new SQLContext(CreateOptions());
            {
                context.Database.OpenConnection();
                context.Database.EnsureCreated();
                (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, countryId: countryId);
                var campaignRepo = CreateCampaignRepository();
                List<CampaignSQL> campaign = new List<CampaignSQL>() { CampaignFactory.FullCampaign() };
                campaign.First().Id = campaignId;
                var cd = context.CountryDelegations.SingleOrDefault(p => p.Id == countryDelegationId);
                campaign.First().SetCampaignGroup(CampaignGroupFactory.NewCreateCampaingGroupSQL("Created", cd));
                campaign.First().SetCountry(context.Countries.SingleOrDefault(p => campaignGroupId == countryId));

                //ACT
                campaignRepo.Object.PatchDraftWithContext(campaign, context);

                //Assert    

            }
        }

        [Fact]
        public void PatchDraftWithContext_WithWrongData_ShoulThrowEx()
        {
            //ARRANGE                        
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryId = 5;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;
            List<int> batchUpdate = new List<int>();

            using var context = new SQLContext(CreateOptions());
            {
                context.Database.OpenConnection();
                context.Database.EnsureCreated();
                (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, countryId : countryId);
                var campaignRepo = CreateCampaignRepository();
                List<CampaignSQL> campaign = new List<CampaignSQL>() { CampaignFactory.FullCampaign() };

                var cd = context.CountryDelegations.SingleOrDefault(p => p.Id == countryDelegationId);
                campaign.First().SetCampaignGroup(CampaignGroupFactory.NewCreateCampaingGroupSQL("Created", cd));
                campaign.First().SetCountry(context.Countries.SingleOrDefault(p => campaignGroupId == countryId));

                //ACT
                Action act = () => campaignRepo.Object.PatchDraftWithContext(campaign, context);

                //Assert    
                act.Should().Throw<Exception>();

            }
        }
        /// <summary>
        /// Review local data - mock is not set correctly in my case
        /// </summary>
        [Fact]
        public void SetDatesWithContext_ShouldWorks_WithCorrectData()
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            string omegaId = "111";
            var launchDate = DateTime.Now.Subtract(TimeSpan.FromDays(1)).Date;
            var dueDate = DateTime.Now.AddDays(8).Date;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, omegaId:omegaId);
            var campaignRepo = CreateCampaignRepository();

            var campaign = GetSimplyCampaignSQLFromContext(context, campaignId);
            
            //Act
            var result = campaignRepo.Object.SetDatesWithContext(omegaId, dueDate, launchDate, context);

            //Assert
            result.Item2["Mock"].FirstOrDefault().Should().BePositive();
            context.Campaigns.SingleOrDefault(p => p.OmegaId == omegaId).DueDate.Should().Be(dueDate.Date);
        }

        [Fact]
        public void UpdatePricings_ShouldThrowException_WithNotExistingMkInCampaign()
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;
            var countrySource = "ES";
            var marketplaceId = "LDA";
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, marketplaceDelegationId: 1);
            var campaignRepo = CreateCampaignRepository();

            var campaign = GetSimplyCampaignSQLFromContext(context, campaignId);
            var financeModes = new List<FinanceModes> { FinanceModes.cash, FinanceModes.leasing };
            var availableFinanceModes = new List<string> { "lease", "sale" };
            //Act
            Action act = () => campaignRepo.Object.UpdateMarketplacePricingsWithContext(financeModes, campaignGroupId, campaign.Id, marketplaceId, availableFinanceModes, countrySource, context, user: "Me");

            //Assert    
            act.Should().Throw<MarketplaceNotAvailableInCampaign>();

        }

        [Fact]
        public void UpdatePricings_ShouldWorks_WithActiveMarketplace()
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;
            var countrySource = "ES";
            var marketplaceId = "Mock";
            var encrypted = Encrypter.Encrypt(marketplaceId);
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, marketplaceDelegationId: 1);
            var campaignRepo = CreateCampaignRepository();

            var campaign = GetSimplyCampaignSQLFromContext(context, campaignId);
            var financeModes = new List<FinanceModes> { FinanceModes.cash, FinanceModes.leasing };
            var availableFinanceModes = new List<string> { "lease", "sale" };
            //Act
            var result = campaignRepo.Object.UpdateMarketplacePricingsWithContext(financeModes, campaignGroupId, campaign.Id, marketplaceId, availableFinanceModes, countrySource, context, user: "Me");

            //Assert    
            context.EntitiesEvolutions.Where(p => p.EntityId == campaignGroupId).Count().Should().Be(1, "A request for the group was created");
            context.Requests.Where(p => p.EntityId == campaignId.ToString() && !p.Status).Count().Should().Be(1, "For each country delegation a request");

        }

        [Fact]
        public void UpdatePricings_ShouldWorksAndNoGenerateRequest_WithActiveMarketplaceButDraft()
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;
            var countrySource = "ES";
            var marketplaceId = "Mock";
            var encrypted = Encrypter.Encrypt(marketplaceId);
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, marketplaceDelegationId: 1);
            var campaignRepo = CreateCampaignRepository();

            var campaign = GetSimplyCampaignSQLFromContext(context, campaignId);
            var financeModes = new List<FinanceModes> { FinanceModes.cash, FinanceModes.leasing };
            var availableFinanceModes = new List<string> { "lease", "sale" };
            //Act
            var result = campaignRepo.Object.UpdateMarketplacePricingsWithContext(financeModes, campaignGroupId, campaign.Id, marketplaceId, availableFinanceModes, countrySource, context, user: "Me", draft: true);

            //Assert    
            context.EntitiesEvolutions.Where(p => p.EntityId == campaignGroupId).Count().Should().Be(1, "A request for the group was created");
            context.Requests.Where(p => p.EntityId == campaignId.ToString() && !p.Status).Count().Should().Be(0, "No request because is draft");

        }

        [Fact]
        public void UpdatePricings_ShouldNotGenerateRequest_WithNotPublishedMarketplace()
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Cancelled;
            var campaignStatus = CampaignStatus.Created;
            var countrySource = "ES";
            var marketplaceId = "Mock";
            var encrypted = Encrypter.Encrypt(marketplaceId);
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, marketplaceDelegationId: 1);
            var campaignRepo = CreateCampaignRepository();

            var campaign = GetSimplyCampaignSQLFromContext(context, campaignId);
            var financeModes = new List<FinanceModes> { FinanceModes.cash, FinanceModes.leasing };
            var availableFinanceModes = new List<string> { "lease", "sale" };
            //Act
            var result = campaignRepo.Object.UpdateMarketplacePricingsWithContext(financeModes, campaignGroupId, campaign.Id, marketplaceId, availableFinanceModes, countrySource, context, user: "Me");

            //Assert    
            context.EntitiesEvolutions.Where(p => p.EntityId == campaignGroupId).Count().Should().Be(1, "A request for the group was created");
            context.Requests.Where(p => p.EntityId == campaignId.ToString() && !p.Status).Count().Should().Be(0, "No request was created");

        }

        /// <summary>
        /// Fill process submission data
        /// </summary>
        /// <param name="countryDelegationId"></param>
        /// <param name="feedType"></param>
        /// <param name="submissionId"></param>
        /// <param name="newStatus"></param>
        /// <param name="newPublicationStatus"></param>
        /// <returns></returns>
        private static ProcessSubmissionData FillProcessSubmissionData(int countryDelegationId, string feedType, int submissionId, FeedStatus newStatus, CampaignMarketplaceStatus newPublicationStatus)
        {
            var processSubmissionData = new ProcessSubmissionData()
            {
                SubmissionId = submissionId,
                Country = "ES",
                FeedType = feedType,
                //Update status
                Status = newStatus,
                //Update valid items
                ValidItems = 99,
                CampaignGroups = new List<CampaignGroupSubmission>()
                {
                    new CampaignGroupSubmission()
                    {
                        MarketplaceId = "Mock",
                        Id = 1,
                        SKU ="SKU",
                        CampaignGroupCountryDelegation = new List<CampaignGroupFeeds.CountryDelegationFeed>()
                        {
                            new CampaignGroupFeeds.CountryDelegationFeed()
                            {
                                CountryDelegationId = countryDelegationId,
                                MarketplaceId = "Mock",
                                //New status
                                PublicationStatus = newPublicationStatus.ToString(),
                                //New Publication Date
                                PublicationDate = DateTime.Now,
                                CancelPublicationDate = null,
                                PublicationErrorDetail = null
                            }
                        }
                    }
                }
            };
            return processSubmissionData;
        }
        /// <summary>
        /// Fill simply campaign
        /// </summary>
        /// <param name="stock"></param>
        /// <param name="campaignGroupId"></param>
        /// <param name="campaignParentId"></param>
        /// <param name="countryDelegationId"></param>
        /// <param name="campaignId"></param>
        /// <param name="publicationStatus"></param>
        /// <param name="campaignStatus"></param>
        /// <param name="ownerCountryCode"></param>
        /// <returns></returns>
        private static SimplyCampaignSQL FillSimplyCampaign(int stock, int campaignGroupId, int campaignParentId, int countryDelegationId, int campaignId, CampaignMarketplaceStatus publicationStatus, CampaignStatus campaignStatus, string ownerCountryCode)
        {
            return new SimplyCampaignSQL()
            {
                CampaignGroupId = campaignGroupId,
                CampaignParentId = campaignParentId,
                Draft = false,
                Id = campaignId,
                OmegaId = "123456789",
                OwnerCountryCode = ownerCountryCode,
                OwnerSubscription = ownerCountryCode,
                CampaignCountryId = "13234",
                CountryCountryCode = ownerCountryCode,                
				PlateNumber = "4564HHH",
                Images = null,
                Sold = false,
                ValidationStatus = campaignStatus.ToString(),
                StockQuantity = stock,
                SimplyCampaignGroupCountryDelegations = new List<SimplyCampaignSQL.SimplyCampaignGroupCountryDelegation>()
                {
                    new SimplyCampaignSQL.SimplyCampaignGroupCountryDelegation()
                    {
                        CountryDelegationId = countryDelegationId,
                        MarketplaceType = "Mock",
                        PublicationStatus = publicationStatus.ToString()
                    }
                }
            };
        }
        [Theory]
        [InlineData("Created", "Published", 1)]
        [InlineData("Created", "Cancelled", 0)]
        [InlineData("Cancelled","Cancelled", 0)]
        public void GetCampaignsByDueLaunch_WithDifferentCampaignStatus_ShouldReturnOnlyCreatedPublishedCampaigns(string campaignStatusParam, string marketplaceStatusParam, int expectedExpired)
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.New(marketplaceStatusParam);
            var campaignStatus = CampaignStatus.New(campaignStatusParam);
            string ownerCountryCode = "ES";
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, duedate: DateTime.Now.Subtract(TimeSpan.FromDays(1)));
            var campaignRepo = CreateCampaignRepository();
            var simplyCampaign = FillSimplyCampaign(stock, campaignGroupId, campaignParentId, countryDelegationId, campaignId, publicationStatus, campaignStatus, ownerCountryCode);

            //Act
            var result = campaignRepo.Object.GetCampaignsByDueLaunchWithContext(out var newCampaigns, out var expiredCampaigns, context);

            context.SaveChanges();

            //Assert    
            expiredCampaigns.Count().Should().Be(expectedExpired);
        }

        [Theory]
        [InlineData(2, null, 10, 1, null, null, null, null, null, null, null, null, false, null, null, null, null, null, null, null, "Created", "Published", null)]
        [InlineData(2, null, 10, 1, null, null, null, null, null, null, null, null, false, null, null, null, null, null, null, null, "Created", "Sold", null)]
        [InlineData(2, null, 10, 1, null, null, null, null, null, null, null, null, false, null, null, null, null, null, null, null, "Created", "Published", "Published")]
        [InlineData(2, null, 10, 1, null, null, null, null, null, null, null, null, false, null, null, null, null, null, null, null, "Created", "PublishingError", "PublishingError")]
        [InlineData(2, null, 10, 1, null, null, null, null, null, null, null, null, false, null, null, null, null, null, null, null, "Created", "Cancelled", "Cancelled")]
        [InlineData(2, null, 10, 1, null, null, null, null, null, null, null, null, false, null, null, null, null, null, null, null, "ImagesError", "Waiting", "ImagesError")]
        public async Task GetCarSearcherByFilter_WithFilterData_ShouldReturnCountOk(int expected
                                                                , string locale
                                                                , int pageSize = 10
                                                                , int page = 1
                                                                , string ids = null
                                                                , string description = null
                                                                , string creationDateFrom = null
                                                                , string creationDateTo = null            
                                                                , string category = null
                                                                , string brand = null
                                                                , string model = null
                                                                , string orderBy = null
                                                                , bool? orderByDesc = false
                                                                , string countryCountryCodes = null
                                                                , string configuration = null
                                                                , string engineType = null
                                                                , string color = null
                                                                , string interiorColor = null
                                                                , string modificationDateFrom = null
                                                                , string modificationDateTo = null
                                                                , string carStatus = null
                                                                , string marketplaceStatus = null
                                                                , string filterCarStatus = null)
            
        {
            //Arrange       
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 1;            
            var publicationStatus = carStatus;
            var campaignStatus = !string.IsNullOrWhiteSpace(carStatus) ? CampaignStatus.New(carStatus) : CampaignStatus.Created;            
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            switch(marketplaceStatus)
            {
                case "Sold":
                    (new InitDatabaseObjectMother(context)).InitCarSearcher(campaignStatus: campaignStatus.Description, publicationStatus: "Published", campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, sold: true);
                    break;
                case "Published":
                    (new InitDatabaseObjectMother(context)).InitCarSearcher(campaignStatus: campaignStatus.Description, publicationStatus: marketplaceStatus, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, sold: false);
                    break;
                default:
                    (new InitDatabaseObjectMother(context)).InitCarSearcher(campaignStatus: campaignStatus.Description, publicationStatus: marketplaceStatus, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, sold: false);
                    break;
            }
            var campaignRepo = CreateCampaignRepositoryRealSTOCK();            

            //Act
            var result = await campaignRepo.GetCarSearcherByFilterWithContext(_dbContext: context, locale: locale, pageSize: pageSize, pageNumber: page, ids: ids, description: description, creationDateFrom: creationDateFrom, creationDateTo: creationDateTo,
                    category: category, brand: brand, model: model, orderBy: orderBy, orderByDesc: orderByDesc, countryCountryCodes: countryCountryCodes, configuration: configuration, engineType: engineType, color: color, 
                    interiorColor: interiorColor, modificationDateFrom: modificationDateFrom, modificationDateTo: modificationDateTo, carStatus: filterCarStatus);
            

            //Assert                
            result.Results.Count.Should().Be(expected,$"{carStatus} - {marketplaceStatus} - {filterCarStatus}");
        }

        [Fact]
        public void UpdateImages_ShouldThrowException_WithNotExistingMkInCampaign()
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;
            var countrySource = "ES";
            var marketplaceId = "LDA";
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, marketplaceDelegationId: 1);
            var campaignRepo = CreateCampaignRepository();

            var campaign = GetSimplyCampaignSQLFromContext(context, campaignId);
            //Act
            Action act = () => campaignRepo.Object.UpdateMarketplaceImagesWithContext(campaignGroupId, campaign.Id, marketplaceId, countrySource, context, user: "Me");

            //Assert    
            act.Should().Throw<MarketplaceNotAvailableInCampaign>();

        }

        [Fact]
        public void UpdateImages_ShouldWorks_WithActiveMarketplace()
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;
            var countrySource = "ES";
            var marketplaceId = "Mock";
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, marketplaceDelegationId: 1);
            var campaignRepo = CreateCampaignRepository();

            var campaign = GetSimplyCampaignSQLFromContext(context, campaignId);
            //Act
            var result = campaignRepo.Object.UpdateMarketplaceImagesWithContext(campaignGroupId, campaign.Id, marketplaceId, countrySource, context, user: "Me");

            //Assert    
            context.EntitiesEvolutions.Where(p => p.EntityId == campaignGroupId).Count().Should().Be(1, "A request for the group was created");
            context.Requests.Where(p => p.EntityId == campaignId.ToString() && !p.Status).Count().Should().Be(1, "For each country delegation a request");
        }

        [Fact]
        public void UpdateImages_WithActiveMarketplaceAndDraft_ShouldWorksWithNoRequest()
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;
            var countrySource = "ES";
            var marketplaceId = "Mock";
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, marketplaceDelegationId: 1);
            var campaignRepo = CreateCampaignRepository();

            var campaign = GetSimplyCampaignSQLFromContext(context, campaignId);
            //Act
            var result = campaignRepo.Object.UpdateMarketplaceImagesWithContext(campaignGroupId, campaign.Id, marketplaceId, countrySource, context, user:"me", draft: true);

            //Assert    
            context.EntitiesEvolutions.Where(p => p.EntityId == campaignGroupId).Count().Should().Be(1, "A request for the group was created");
            context.Requests.Where(p => p.EntityId == campaignId.ToString() && !p.Status).Count().Should().Be(0, "No request because draft");
        }

        [Fact]
        public void UpdateImages_ShouldNotGenerateRequest_WithNotPublishedMarketplace()
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Cancelled;
            var campaignStatus = CampaignStatus.Created;
            var countrySource = "ES";
            var marketplaceId = "Mock";
            var encrypted = Encrypter.Encrypt(marketplaceId);
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, marketplaceDelegationId: 1);
            var campaignRepo = CreateCampaignRepository();

            var campaign = GetSimplyCampaignSQLFromContext(context, campaignId);
            //Act
            var result = campaignRepo.Object.UpdateMarketplaceImagesWithContext(campaignGroupId, campaign.Id, marketplaceId, countrySource, context, user: "Me");

            //Assert    
            context.EntitiesEvolutions.Where(p => p.EntityId == campaignGroupId).Count().Should().Be(1, "A request for the group was created");
            context.Requests.Where(p => p.EntityId == campaignId.ToString() && !p.Status).Count().Should().Be(0, "No request was created");

        }

        [Fact]
        public void UpdateMetadata_ShouldThrowException_WithNotExistingMkInCampaign()
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;
            var countrySource = "ES";
            var marketplaceId = "LDA";
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, marketplaceDelegationId: 1);
            var campaignRepo = CreateCampaignRepository();

            var campaign = GetSimplyCampaignSQLFromContext(context, campaignId);
            //Act
            Action act = () => campaignRepo.Object.UpdateMarketplaceMetadataWithContext(new UpdateMetadataInfo(campaignGroupId, campaign.Id, marketplaceId, countrySource, "Me", false), context );

            //Assert    
            act.Should().Throw<MarketplaceNotAvailableInCampaign>();

        }

        [Fact]
        public void UpdateMetadata_ShouldWorks_WithActiveMarketplace()
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;
            var countrySource = "ES";
            var marketplaceId = "Mock";
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, marketplaceDelegationId: 1);
            var campaignRepo = CreateCampaignRepository();

            var campaign = GetSimplyCampaignSQLFromContext(context, campaignId);
            //Act
            var result = campaignRepo.Object.UpdateMarketplaceMetadataWithContext(new UpdateMetadataInfo(campaignGroupId, campaign.Id, marketplaceId, countrySource, "Me",false), context);

            //Assert    
            context.EntitiesEvolutions.Where(p => p.EntityId == campaignGroupId).Count().Should().Be(1, "A request for the group was created");
            context.Requests.Where(p => p.EntityId == campaignId.ToString() && !p.Status).Count().Should().Be(1, "For each country delegation a request");
        }

        [Fact]
        public void UpdateMetadata_ShouldWorksWithNoRequest_WithActiveMarketplaceAndDraft()
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Published;
            var campaignStatus = CampaignStatus.Created;
            var countrySource = "ES";
            var marketplaceId = "Mock";
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, marketplaceDelegationId: 1);
            var campaignRepo = CreateCampaignRepository();

            var campaign = GetSimplyCampaignSQLFromContext(context, campaignId);
            //Act
            var result = campaignRepo.Object.UpdateMarketplaceMetadataWithContext(new UpdateMetadataInfo(campaignGroupId, campaign.Id, marketplaceId, countrySource, "Me", true),context);

            //Assert    
            context.EntitiesEvolutions.Where(p => p.EntityId == campaignGroupId).Count().Should().Be(1, "A request for the group was created");
            context.Requests.Where(p => p.EntityId == campaignId.ToString() && !p.Status).Count().Should().Be(0, "No request because is draft");
        }

        [Fact]
        public void UpdateMetadata_ShouldNotGenerateRequest_WithNotPublishedMarketplace()
        {
            //Arrange
            int stock = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationId = 1;
            int campaignId = 789987;
            var publicationStatus = CampaignMarketplaceStatus.Cancelled;
            var campaignStatus = CampaignStatus.Created;
            var countrySource = "ES";
            var marketplaceId = "Mock";
            var encrypted = Encrypter.Encrypt(marketplaceId);
            using var context = new SQLContext(CreateOptions());
            context.Database.OpenConnection();
            context.Database.EnsureCreated();
            (new InitDatabaseObjectMother(context)).InitCampaignMockSpain(1, stock, campaignStatus.Description, publicationStatus.Description, campaignId: campaignId, countryDelegationId: countryDelegationId, campaignGroupId: campaignGroupId, campaignParentId: campaignParentId, marketplaceDelegationId: 1);
            var campaignRepo = CreateCampaignRepository();

            var campaign = GetSimplyCampaignSQLFromContext(context, campaignId);
            //Act
            var result = campaignRepo.Object.UpdateMarketplaceMetadataWithContext(new UpdateMetadataInfo(campaignGroupId, campaign.Id, marketplaceId, countrySource,"", false), context);

            //Assert    
            context.EntitiesEvolutions.Where(p => p.EntityId == campaignGroupId).Count().Should().Be(1, "A request for the group was created");
            context.Requests.Where(p => p.EntityId == campaignId.ToString() && !p.Status).Count().Should().Be(0, "No request was created");

        }

        private static DbContextOptions<SQLContext> CreateOptions()
        {
            SqliteConnection connection = CreateConnection();

            var options = new DbContextOptionsBuilder<SQLContext>()
                .UseSqlite(connection)
                .Options;
            return options;
        }

        private static SqliteConnection CreateConnection()
        {
            //Arrange
            var connectionStringBuilder = new SqliteConnectionStringBuilder { DataSource = ":memory:" };
            var connection = new SqliteConnection(connectionStringBuilder.ToString());            
            return connection;
        }
    }
}

