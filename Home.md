Teniendo en cuenta los cambios que hemos hecho en el repositorio y que ya hemos hecho tests para ellos, en el service tengo lo siguiente:

        public async Task<List<CampaignErroredResultData>> RetryRequestsErrored(CampaignsErroredSolvingCommand command)
        {
            ValidateErroredRequest(command);

            var results = new List<CampaignErroredResultData>();

            var groupedByMarketplace = command.ErroredRequestData.GroupBy(x => new { x.MarketplaceId, x.Error });

            foreach (var group in groupedByMarketplace)
            {
                var campaignsId = group.Select(x => x.Id).ToList();
                var marketplaceId = group.Key.MarketplaceId;

                if (!Enum.TryParse(group.Key.Error, out RequestErrorTypeEnum errorType))
                    throw new ArgumentException(group.Key.Error);

                ErroredRequestsData requestsData = new()
                {
                    CampaignsId = campaignsId,
                    MarketplaceId = marketplaceId,
                    ErrorType = errorType,
                    CountryCode = command.CountryCode
                };

                var erroredRequests = await _requestRepository.GetErroredRequests(requestsData);

                List<CampaignErroredResultData> resultsWithoutRequest = CheckErrorsRequestCount(erroredRequests, campaignsId, marketplaceId).ToList();

                if (resultsWithoutRequest?.Count > 0)
                    results.AddRange(resultsWithoutRequest);

                SolveErroredRequests(results, marketplaceId, errorType, erroredRequests);
            }

            return results;
        }


Este es el constructor:

        public CampaignService(RepositorySQLServer.Repositories.ICampaignRepository campaignRepository, ICampaignParentRepository campaignParentRepository,
                        IMapper mapper, IEntityEvolutionRepository entityEvolutionRepository, IOrderRepository orderRepository,
                        IBatchRepository batchRepository, IBatchCampaignRepository batchCampaignRepository,
                        ICampaignGroupRepository campaignGroupRepository, IPlasmaLogger plasmaLogger, ICampaignOfferRepository campaignOfferRepository,
                        ICampaignGroupCountryDelegationRepository campaignGroupCountryDelegationRepository, ICampaignGroupQueries campaignGroupQueries,
                        IValidator<CarSearchersQueryCommand> carSearchersQueryValidator,
                        IValidator<CampaignsErroredQueryCommand> campaignsErroredQueryValidator,
                        IValidator<CampaignsErroredSolvingCommand> campaignsErroredSolvingCommand,
                        IRequestRepository requestRepository)
        {
            _campaignRepository = campaignRepository;
            _campaignParentRepository = campaignParentRepository;
            _mapper = mapper;
            _entityEvolutionRepository = entityEvolutionRepository;
            _orderRepository = orderRepository;
            _batchRepository = batchRepository;
            _batchCampaignRepository = batchCampaignRepository;
            _campaignGroupRepository = campaignGroupRepository;
            _plasmaLogger = plasmaLogger;
            _campaignOfferRepository = campaignOfferRepository;
            _campaignGroupCountryDelegationRepository = campaignGroupCountryDelegationRepository;
            _campaignGroupQueries = campaignGroupQueries;
            _carSearchersQueryValidator = carSearchersQueryValidator;
            _campaignsErroredQueryValidator = campaignsErroredQueryValidator;
            _campaignsErroredSolvingCommand = campaignsErroredSolvingCommand;
            _requestRepository = requestRepository;
        }


Y este es el archivo de tests L0 del service:

using Ald.Omega.Dispatcher.Domain;
using Omega.Business.Base.Enums;
using Ald.Omega.PlasmaLogger.Interfaces;
using Ald.OmegaAdmin.Business.Model;
using AutoMapper;
using FluentAssertions;
using Infrastructure;
using Moq;
using OmegaAdminAPI.ReportModels;
using OmegaAdminAPI.Tests.Factories;
using RepositorySQLServer.Queries;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using System.Threading.Tasks;
using Xunit;
using static Infrastructure.InfrastructureConstants;
using Ald.Omega.Dispatcher.Domain.Views;
using Omega.Business;
using Ald.Omega.Dispatcher.Application.Campaigns;
using FluentValidation;
using Ald.Omega.Dispatcher.Application.Campaigns.CampaignCommands;


namespace OmegaAdminAPI.Tests.ServicesTest
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class CampaignServiceUnitTest_L0
    {
        protected Mock<OmegaAdminAPI.Services.CampaignService> _campaignService = null;
        protected Mock<IPlasmaLogger> _plasmaLogger = null;
        protected Mock<RepositorySQLServer.Repositories.ICampaignRepository> _campaignRepository = null;
        protected Mock<ICampaignParentRepository> _campaignParentRepository = null;
        protected Mock<IMapper> _mapper = null;
        protected Mock<IEntityEvolutionRepository> _entityEvolutionRepository = null;
        protected Mock<IOrderRepository> _orderRepository = null;
        protected Mock<IBatchRepository> _batchRepository = null;
        protected Mock<IBatchCampaignRepository> _batchCampaignRepository = null;
        protected Mock<ICampaignGroupRepository> _campaignGroupRepository = null;
        protected Mock<ICampaignOfferRepository> _campaignOfferRepository = null;
        protected Mock<ICampaignGroupCountryDelegationRepository> _campaignGroupCountryDelegationRepository = null;
        protected Mock<ICampaignGroupQueries> _campaignGroupQueries;
        protected Mock<IValidator<CarSearchersQueryCommand>> _carSearchersQueryValidator;
        protected Mock<IValidator<CampaignsErroredQueryCommand>> _campaignsErroredQueryValidator;
        protected Mock<IValidator<CampaignsErroredSolvingCommand>> _campaignsErroredSolvingCommand;
        protected Mock<IRequestRepository> _requestRepository;

        public CampaignServiceUnitTest_L0()
        {
            _plasmaLogger = new Mock<IPlasmaLogger>();
            _plasmaLogger.Setup(p => p.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>()));//.Returns(true);

            _campaignRepository = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            _campaignParentRepository = new Mock<ICampaignParentRepository>();
            _mapper = new Mock<IMapper>();
            _entityEvolutionRepository = new Mock<IEntityEvolutionRepository>();
            _orderRepository = new Mock<IOrderRepository>();
            _batchRepository = new Mock<IBatchRepository>();
            _batchCampaignRepository = new Mock<IBatchCampaignRepository>();
            _campaignGroupRepository = new Mock<ICampaignGroupRepository>();
            _campaignOfferRepository = new Mock<ICampaignOfferRepository>();
            _campaignGroupCountryDelegationRepository = new Mock<ICampaignGroupCountryDelegationRepository>();
            _campaignGroupQueries = new Mock<ICampaignGroupQueries>();
            _carSearchersQueryValidator = new Mock<IValidator<CarSearchersQueryCommand>>();
            _campaignsErroredQueryValidator = new Mock<IValidator<CampaignsErroredQueryCommand>>();
            _campaignsErroredSolvingCommand = new Mock<IValidator<CampaignsErroredSolvingCommand>>();
            _requestRepository = new Mock<IRequestRepository>();

            _campaignService = new Mock<OmegaAdminAPI.Services.CampaignService>(_campaignRepository.Object, _campaignParentRepository.Object,
                                _mapper.Object, _entityEvolutionRepository.Object, _orderRepository.Object,
                                _batchRepository.Object, _batchCampaignRepository.Object,
                                _campaignGroupRepository.Object, _plasmaLogger.Object, _campaignOfferRepository.Object,
                                _campaignGroupCountryDelegationRepository.Object, _campaignGroupQueries.Object, 
                                _carSearchersQueryValidator.Object, _campaignsErroredQueryValidator.Object, _campaignsErroredSolvingCommand.Object, _requestRepository.Object)
            {
                CallBase = true
            };
            _campaignService.Setup(p => p.GetCampaignASINInfo(It.IsAny<string>(), It.IsAny<string>())).Returns((1, 1));
        }

        [Fact]
        public void GetCampaignById_should_returnCampaign()
        {
            CampaignSQL campaignSQL = new CampaignSQL();
            // arrange 
            _campaignRepository.Setup(x => x.GetByIds(It.IsAny<string>(), It.IsAny<IdType>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>())).Returns(campaignSQL);

            // act
            var result = _campaignService.Object.GetCampaignById(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<IdType>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>());

            // assert			
            result.Should().Be(campaignSQL, "CampaignGroupSQL returned");
        }

        [Fact]
        public void GetCampaignById_should_returnException()
        {
            // arrange 
            _campaignRepository.Setup(x => x.GetByIds(It.IsAny<string>(), It.IsAny<IdType>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>())).Throws<Exception>();

            // act			
            Action act = () => _campaignService.Object.GetCampaignById(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<IdType>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>());

            // assert	
            act.Should().Throw<Exception>();
        }

        [Fact]
        public void GetGroupsByCountry_should_returnCampaignList()
        {
            // arrange 						
            _campaignGroupQueries.Setup(x => x.GetGroupsByCountry(It.IsAny<string>(), It.IsAny<int?>(), It.IsAny<int>())).Returns(CampaignFactory.GetStockReportModelListPaged());
            _mapper.Setup(x => x.Map<PagedResult<StockReport>>(It.IsAny<PagedResult<StockReportModel>>())).Returns(CampaignFactory.GetListStockReport());

            // act
            var result = _campaignService.Object.GetGroupsByCountry(It.IsAny<string>(), It.IsAny<int>(), It.IsAny<int>());

            // assert			
            result.Results.Should().HaveCount(CampaignFactory.GetStockReportModelList().Count, "Get a StockReportData list");
        }

        [Fact]
        public async Task UpdateCampaignStatus_NotNull()
        {
            // arrange 
            _campaignRepository.Setup(x => x.UpdateCampaignStatus(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>())).Returns(Task.CompletedTask);

            // act
            await _campaignService.Object.UpdateCampaignStatus(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>());
        }

        [Fact]
        public async Task UpdateCampaignStatus_should_returnException()
        {
            // arrange 
            _campaignRepository.Setup(x => x.UpdateCampaignStatus(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>())).Throws<Exception>();

            // act						
            Func<Task> act = async () =>
            {
                await _campaignService.Object.UpdateCampaignStatus(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>());
            };

            // assert						
            await act.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public async Task UpdateCampaignASINOk_UnitTestAsync()
        {
            // arrange 
            _campaignRepository.Setup(x => x.UpdateCampaignASIN(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>())).Returns(Task.FromResult(true));

            // act
            await _campaignService.Object.UpdateCampaignASIN("1", "ASIN", "Mock");

            //assert
            _campaignRepository.Verify(x => x.UpdateCampaignASIN(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>()), Times.Once());
            // assert	
        }

        [Fact]
        public async Task UpdateCampaignASIN_ThrowsException_UnitTestAsync()
        {
            // arrange 
            _campaignRepository.Setup(x => x.UpdateCampaignASIN(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>())).Throws<Exception>();

            // act			
            Func<Task> act = async () =>
            {
                await _campaignService.Object.UpdateCampaignASIN(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>());
            };

            // assert						
            await act.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public async Task UpdateCampaignASIN_NoHasValue()
        {
            // arrange 
            _campaignRepository.Setup(x => x.UpdateCampaignASIN(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>())).Returns(Task.CompletedTask);

            // act			
            Func<Task> act = async () =>
            {
                await _campaignService.Object.UpdateCampaignASIN(null, It.IsAny<string>(), It.IsAny<string>());
            };

            // assert			
            await act.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public async Task GetCampaignsForConsoleHome_should_returnCampaignList()
        {
            // arrange 
            _mapper.Setup(x => x.Map<List<Campaign>>(It.IsAny<List<CampaignSQL>>())).Returns(new List<Campaign>() { new Campaign() });
            _campaignRepository.Setup(x => x.GetCampaigns()).ReturnsAsync(new List<CampaignSQL>() { new CampaignSQL() });

            // act
            var result = await _campaignService.Object.GetCampaignsForConsoleHome();

            // assert            
            result.Should().HaveCount(1, "Get a Campaign list");
        }

        [Fact]
        public async Task GetCampaignsForConsoleHome_IsNull()
        {
            List<CampaignSQL> campaignSQLs = null;
            // arrange 
            _mapper.Setup(x => x.Map<List<Campaign>>(It.IsAny<List<CampaignSQL>>())).Returns(CampaignFactory.GetCampaignList());
            _campaignRepository.Setup(x => x.GetCampaigns()).ReturnsAsync(campaignSQLs);

            // act
            var result = await _campaignService.Object.GetCampaignsForConsoleHome();

            // assert			
            result.Should().HaveCount(0);
        }

        [Fact]
        public async Task GetCampaignsForConsoleHome_should_returnException()
        {
            // arrange 			
            _campaignRepository.Setup(x => x.GetCampaigns()).Throws<Exception>(); ;

            // act			
            Func<Task> act = async () =>
            {
                await _campaignService.Object.GetCampaignsForConsoleHome();
            };

            // assert
            await act.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public async Task GetCampaignsEvolution_should_returnCampaignEvolutionList()
        {
            // arrange 		
            _mapper.Setup(x => x.Map<List<CampaignEvolution>>(It.IsAny<List<CampaignEvolutionSQL>>())).Returns(CampaignFactory.NewCampaignEvolutionPagedResult().Results.ToList());
            _campaignRepository.Setup(x => x.GetCampaignsByCountryWithContext(It.IsAny<string>(), It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<string>(),
                It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<bool?>(), It.IsAny<StockOperator?>(), It.IsAny<StockOperator?>(), It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync(CampaignFactory.NewCampaignEvolutionSQLPagedResult());

            // act
            var result = await _campaignService.Object.GetCampaignsEvolution(It.IsAny<string>(), It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>());

            // assert            
            result.Results.Should().HaveCount(CampaignFactory.NewCampaignEvolutionSQLPagedResult().Results.Count, "Get a CampaignsEvolution list");
        }

        [Fact]
        public async Task GetCampaignsEvolution_should_returnException()
        {
            // arrange 
            _mapper.Setup(x => x.Map<List<CampaignEvolution>>(It.IsAny<List<CampaignEvolutionSQL>>())).Returns(CampaignFactory.NewCampaignEvolutionPagedResult().Results.ToList());
            _campaignRepository.Setup(x => x.GetCampaignsByCountryWithContext(It.IsAny<string>(), It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<string>(),
                It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<bool?>(), It.IsAny<StockOperator?>(), It.IsAny<StockOperator?>(), It.IsAny<string>(), It.IsAny<string>())).Throws<Exception>();

            // act			            			
            Func<Task> act = async () =>
            {
                await _campaignService.Object.GetCampaignsEvolution(It.IsAny<string>(), It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>());
            };

            // assert
            await act.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public async Task GetCampaignsEvolutionMap_should_returnMappingException()
        {
            // arrange 
            _mapper.Setup(x => x.Map<List<CampaignEvolution>>(It.IsAny<List<CampaignEvolutionSQL>>())).Throws<Exception>();
            _campaignRepository.Setup(x => x.GetCampaignsByCountryWithContext(It.IsAny<string>(), It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<string>(),
                It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<bool?>(), It.IsAny<StockOperator?>(), It.IsAny<StockOperator?>(), It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync(CampaignFactory.NewCampaignEvolutionSQLPagedResult());

            // act			            
            Func<Task> act = async () =>
            {
                await _campaignService.Object.GetCampaignsEvolution(It.IsAny<string>(), It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>());
            };

            // assert
            await act.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public async Task GetCampaignEvolutionDetail_IdIsCero()
        {
            Campaign campaig = new Campaign();
            // arrange 
            _mapper.Setup(x => x.Map<Campaign>(It.IsAny<CampaignSQL>())).Returns(campaig);
            _campaignRepository.Setup(x => x.GetByIdAndOwner(It.IsAny<string>(), It.IsAny<List<string>>(), It.IsAny<bool>(), It.IsAny<string>())).ReturnsAsync(new CampaignSQL());

            // act
            var result = await _campaignService.Object.GetCampaignEvolutionDetail(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>());

            // assert						
            result.Should().Be(campaig, "Campaign returned");
        }

        [Fact]
        public async Task GetCampaignEvolutionDetail_IdGreaterThanCero()
        {
            Campaign campaig = new Campaign();
            // arrange 
            _mapper.Setup(x => x.Map<Campaign>(It.IsAny<CampaignSQL>())).Returns(campaig);
            _campaignRepository.Setup(x => x.GetByIdAndOwner(It.IsAny<string>(), It.IsAny<List<string>>(), It.IsAny<bool>(), It.IsAny<string>())).ReturnsAsync(new CampaignSQL());

            // act
            var result = await _campaignService.Object.GetCampaignEvolutionDetail(123, It.IsAny<string>(), It.IsAny<string>());

            // assert									
            result.Should().Be(campaig, "Campaign returned");
        }

        [Fact]
        public async Task GetCampaignEvolutionDetail_IdIsCero_should_returnException()
        {
            // arrange 
            _mapper.Setup(x => x.Map<Campaign>(It.IsAny<CampaignSQL>())).Returns(new Campaign());
            _campaignRepository.Setup(x => x.GetByIdAndOwner(It.IsAny<string>(), It.IsAny<List<string>>(), It.IsAny<bool>(), It.IsAny<string>())).Throws<Exception>();

            // act			
            Func<Task> act = async () =>
            {
                await _campaignService.Object.GetCampaignEvolutionDetail(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>());
            };

            // assert			
            await act.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public async Task GetCampaignEvolutionDetail_IdGreaterThanCero_should_returnException()
        {
            // arrange 
            _mapper.Setup(x => x.Map<Campaign>(It.IsAny<CampaignSQL>())).Returns(new Campaign());
            _campaignRepository.Setup(x => x.GetByIdAndOwner(It.IsAny<string>(), It.IsAny<List<string>>(), It.IsAny<bool>(), It.IsAny<string>())).Throws<Exception>();

            // act			
            Func<Task> act = async () =>
            {
                await _campaignService.Object.GetCampaignEvolutionDetail(123, It.IsAny<string>(), It.IsAny<string>());
            };

            // assert			
            await act.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public async Task GetCampaignEvolutionDetail_IdIsCero_should_returnMappingException()
        {
            // arrange 
            _mapper.Setup(x => x.Map<Campaign>(It.IsAny<CampaignSQL>())).Throws<Exception>();
            _campaignRepository.Setup(x => x.GetByIdAndOwner(It.IsAny<string>(), It.IsAny<List<string>>(), It.IsAny<bool>(), It.IsAny<string>())).ReturnsAsync(new CampaignSQL());

            // act			
            Func<Task> act = async () =>
            {
                await _campaignService.Object.GetCampaignEvolutionDetail(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>());
            };

            // assert			
            await act.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public async Task GetCampaignEvolutionDetail_IdGreaterThanCero_should_returnMappingException()
        {
            // arrange 
            _mapper.Setup(x => x.Map<Campaign>(It.IsAny<CampaignSQL>())).Throws<Exception>();
            _campaignRepository.Setup(x => x.GetByIdAndOwner(It.IsAny<string>(), It.IsAny<List<string>>(), It.IsAny<bool>(), It.IsAny<string>())).ReturnsAsync(new CampaignSQL());

            // act			
            Func<Task> act = async () =>
            {
                await _campaignService.Object.GetCampaignEvolutionDetail(123, It.IsAny<string>(), It.IsAny<string>());
            };

            // assert			
            await act.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public async Task GetCampaignDetails_should_returnCampaign()
        {
            CampaignSQL campaignSQL = new CampaignSQL();
            // arrange 
            _mapper.Setup(x => x.Map<Campaign>(It.IsAny<CampaignSQL>())).Returns(new Campaign());
            _campaignRepository.Setup(x => x.GetByIdAndOwner(It.IsAny<string>(), It.IsAny<List<string>>(), It.IsAny<bool>(), It.IsAny<string>())).ReturnsAsync(campaignSQL);

            // act
            var result = await _campaignService.Object.GetCampaignDetails(It.IsAny<string>(), It.IsAny<List<string>>(), It.IsAny<string>());

            // assert						
            result.Should().Be(campaignSQL, "Campaign returned");
        }

        [Fact]
        public async Task GetCampaignDetails_should_returnException()
        {
            // arrange 
            _mapper.Setup(x => x.Map<Campaign>(It.IsAny<CampaignSQL>())).Returns(new Campaign());
            _campaignRepository.Setup(x => x.GetByIdAndOwner(It.IsAny<string>(), It.IsAny<List<string>>(), It.IsAny<bool>(), It.IsAny<string>())).Throws<Exception>();

            // act			
            Func<Task> act = async () =>
            {
                await _campaignService.Object.GetCampaignDetails(It.IsAny<string>(), It.IsAny<List<string>>(), It.IsAny<string>());
            };

            // assert			
            await act.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public async Task GetCampaignPricingsByOmegaId_should_returnCampaignGroupPricing()
        {
            // arrange 
            _mapper.Setup(x => x.Map<List<CampaignGroupPricing>>(It.IsAny<List<PricingGroupSQL>>())).Returns(new List<CampaignGroupPricing>() { new CampaignGroupPricing(), new CampaignGroupPricing() });
            _campaignRepository.Setup(x => x.GetPricingsByOmegaId(It.IsAny<string>())).ReturnsAsync(new List<PricingGroupSQL>());

            // act
            var result = await _campaignService.Object.GetCampaignPricingsByOmegaId(It.IsAny<string>());

            // assert			
            Assert.IsType<List<CampaignGroupPricing>>(result);

            result.Should().HaveCount(2, "Get a CampaignGroupPricing list");
        }

        [Fact]
        public async Task GetCampaignPricingsByOmegaId_should_returnException()
        {
            // arrange 
            _mapper.Setup(x => x.Map<List<CampaignGroupPricing>>(It.IsAny<List<PricingGroupSQL>>())).Returns(new List<CampaignGroupPricing>() { new CampaignGroupPricing(), new CampaignGroupPricing() });
            _campaignRepository.Setup(x => x.GetPricingsByOmegaId(It.IsAny<string>())).Throws<Exception>();

            // act			
            Func<Task> act = async () =>
            {
                await _campaignService.Object.GetCampaignPricingsByOmegaId(It.IsAny<string>());
            };

            // assert			
            await act.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public async Task GetCampaignPricingsByOmegaId_should_returnMappingException()
        {
            // arrange 
            _mapper.Setup(x => x.Map<List<CampaignGroupPricing>>(It.IsAny<List<PricingGroupSQL>>())).Throws<Exception>();
            _campaignRepository.Setup(x => x.GetPricingsByOmegaId(It.IsAny<string>())).ReturnsAsync(new List<PricingGroupSQL>());

            // act			
            Func<Task> act = async () =>
            {
                await _campaignService.Object.GetCampaignPricingsByOmegaId(It.IsAny<string>());
            };

            // assert			
            await act.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public async Task GetCampaignMarketplaces_should_returnCampaignGroupCountryDelegationSQLList()
        {
            // arrange 			
            _campaignRepository.Setup(x => x.GetByOmegaId(It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>())).Returns(new CampaignSQL() { CampaignGroup = new CampaignGroupSQL() });
            _campaignGroupCountryDelegationRepository.Setup(x => x.GetListByCampaignGroupIdAsync(It.IsAny<int>())).ReturnsAsync(new List<CampaignGroupCountryDelegationSQL>() { new CampaignGroupCountryDelegationSQL() });

            // act
            var result = await _campaignService.Object.GetCampaignMarketplaces(It.IsAny<string>());

            // assert									
            result.Should().HaveCount(1, "Get a CampaignGroupCountryDelegationSQL list");
        }

        [Fact]
        public async Task GetCampaignMarketplaces_should_returnEmptyList()
        {
            CampaignSQL campaignSQL = null;
            // arrange 			
            _campaignRepository.Setup(x => x.GetByOmegaId(It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>())).Returns(campaignSQL);

            // act
            var result = await _campaignService.Object.GetCampaignMarketplaces(It.IsAny<string>());

            // assert									
            result.Should().HaveCount(0, "CampaignGroupCountryDelegationSQL list is empty");
        }

        [Fact]
        public async Task GetCampaignMarketplaces_should_returnException_GetByOmegaId()
        {
            // arrange 			
            _campaignRepository.Setup(x => x.GetByOmegaId(It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>())).Throws<Exception>();
            _campaignGroupCountryDelegationRepository.Setup(x => x.GetListByCampaignGroupIdAsync(It.IsAny<int>())).ReturnsAsync(new List<CampaignGroupCountryDelegationSQL>() { new CampaignGroupCountryDelegationSQL() });

            // act			
            Func<Task> act = async () =>
            {
                await _campaignService.Object.GetCampaignMarketplaces(It.IsAny<string>());
            };

            // assert			
            await act.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public async Task GetCampaignMarketplaces_should_returnException_GetListByCampaignGroupIdAsync()
        {
            // arrange 			
            _campaignRepository.Setup(x => x.GetByOmegaId(It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>(), It.IsAny<bool>())).Returns(new CampaignSQL());
            _campaignGroupCountryDelegationRepository.Setup(x => x.GetListByCampaignGroupIdAsync(It.IsAny<int>())).Throws<Exception>();

            // act			
            Func<Task> act = async () =>
            {
                await _campaignService.Object.GetCampaignMarketplaces(It.IsAny<string>());
            };

            // assert			
            await act.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public async Task GetCampaignsEvolutionReportData_should_returnCampaignEvolutionReportList()
        {
            // arrange 		
            _mapper.Setup(x => x.Map<List<CampaignEvolutionReport>>(It.IsAny<List<CampaignEvolutionSQL>>())).Returns(CampaignFactory.GetCampaignEvolutionReportList().ToList());
            SetupCampaignRespository();

            // act
            var result = await _campaignService.Object.GetCampaignsEvolutionReportData(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<bool?>(), It.IsAny<StockOperator?>(), It.IsAny<StockOperator?>());

            // assert            
            result.Should().HaveCount(CampaignFactory.GetCampaignEvolutionReportList().Count, "Get a CampaignEvolutionReport list");
        }

        [Fact]
        public async Task GetCampaignsEvolutionReportDataWithException_should_returnException()
        {
            // arrange 		
            _mapper.Setup(x => x.Map<List<CampaignEvolutionReport>>(It.IsAny<List<CampaignEvolutionSQL>>())).Returns(CampaignFactory.GetCampaignEvolutionReportList().ToList());
            SetupCampaignRespository(true);

            // act			
            Func<Task> act = async () =>
            {
                await _campaignService.Object.GetCampaignsEvolutionReportData(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<bool?>(), It.IsAny<StockOperator?>(), It.IsAny<StockOperator?>());
            };

            // assert			
            await act.Should().ThrowAsync<Exception>();
        }

        private void SetupCampaignRespository(bool withException = false)
        {
            if (withException)
            {
                _campaignRepository.Setup(x => x.GetCampaignsByCountryWithContext(It.IsAny<string>(), It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>(), It.IsAny<string>(),
                                It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<bool?>(), It.IsAny<StockOperator?>(), It.IsAny<StockOperator?>(), It.IsAny<string>(), It.IsAny<string>())).Throws<Exception>();
            }
            else
            {
                _campaignRepository.Setup(x => x.GetCampaignsByCountryWithContext(It.IsAny<string>(), It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>(), It.IsAny<string>(),
                    It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<bool?>(), It.IsAny<StockOperator?>(), It.IsAny<StockOperator?>(), It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync(CampaignFactory.NewCampaignEvolutionSQLPagedResult());
            }
        }

        [Fact]
        public async Task GetCampaignsEvolutionReportData_withMapException_shouldReturnMapException()
        {
            // arrange 		
            _mapper.Setup(x => x.Map<List<CampaignEvolutionReport>>(It.IsAny<List<CampaignEvolutionSQL>>())).Throws<Exception>();
            SetupCampaignRespository();

            // act			
            Func<Task> act = async () =>
            {
                await _campaignService.Object.GetCampaignsEvolutionReportData(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<bool?>(), It.IsAny<StockOperator?>(), It.IsAny<StockOperator?>());
            };

            // assert			
            await act.Should().ThrowAsync<Exception>();

            // arrange 		
            _mapper.Setup(x => x.Map<List<CampaignEvolutionReport>>(It.IsAny<List<CampaignEvolutionSQL>>())).Throws<AutoMapperMappingException>();
            _campaignRepository.Setup(x => x.GetCampaignsByCountryWithContext(It.IsAny<string>(), It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<string>(),
                It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<bool?>(), It.IsAny<StockOperator?>(), It.IsAny<StockOperator?>(), It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync(CampaignFactory.NewCampaignEvolutionSQLPagedResult());

            // act			
            act = async () =>
            {
                await _campaignService.Object.GetCampaignsEvolutionReportData(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<bool?>(), It.IsAny<StockOperator?>(), It.IsAny<StockOperator?>());
            };

            // assert			
            await act.Should().ThrowAsync<AutoMapperMappingException>();
        }

        [Fact]
        public async Task GetBatchsList_withParams_shouldReturnBatchList()
        {
            // arrange 	
            int batchId = 123;

            _batchRepository.Setup(x => x.GetPaginatedListAsync(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync(BatchFactory.NewPagedResultBatchConsole());
            _batchRepository.Setup(x => x.GetList()).Returns(BatchFactory.NewListBatchSQL());
            _batchRepository.Setup(x => x.GetListAsync()).ReturnsAsync(BatchFactory.NewListBatchSQL());
            _batchCampaignRepository.Setup(x => x.GetCampaignsBatchNumberByBatchId(It.IsAny<int>())).ReturnsAsync(batchId);
            _mapper.Setup(x => x.Map<List<Batch>>(It.IsAny<List<BatchConsole>>())).Returns(BatchFactory.NewListBatch());

            // act
            var result = await _campaignService.Object.GetBatchsList(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>());

            // assert									
            result.Results.Should().HaveCount(BatchFactory.NewListBatch().Count(), "Get a Batch list");
        }

        [Fact]
        public async Task GetBatchsList_withMapException_shouldReturnException()
        {
            // arrange 
            int batchId = 12;

            _batchRepository.Setup(x => x.GetPaginatedListAsync(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>(), It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync(BatchFactory.NewPagedResultBatchConsole());
            _batchRepository.Setup(x => x.GetList()).Returns(BatchFactory.NewListBatchSQL());
            _batchRepository.Setup(x => x.GetListAsync()).ReturnsAsync(BatchFactory.NewListBatchSQL());
            _batchCampaignRepository.Setup(x => x.GetCampaignsBatchNumberByBatchId(It.IsAny<int>())).ReturnsAsync(batchId);
            _mapper.Setup(x => x.Map<List<Batch>>(It.IsAny<List<BatchConsole>>())).Throws<Exception>();

            // act			
            Func<Task> act = async () =>
            {
                await _campaignService.Object.GetBatchsList(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>());
            };

            // assert			
            await act.Should().ThrowAsync<Exception>();

            // arrange 							
            _mapper.Setup(x => x.Map<List<Batch>>(It.IsAny<List<BatchConsole>>())).Throws<AutoMapperMappingException>();

            // act			
            act = async () =>
            {
                await _campaignService.Object.GetBatchsList(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>());
            };

            // assert			
            await act.Should().ThrowAsync<AutoMapperMappingException>();
        }

        [Fact]
        public async Task GetBatchsDetail_withParams_shouldReturnBatch()
        {
            // arrange 
            int? page = 1;
            int? pageSize = 10;

            _mapper.Setup(x => x.Map<List<CampaignEvolutionReport>>(It.IsAny<List<CampaignEvolutionSQL>>())).Returns(CampaignFactory.GetCampaignEvolutionReportList().ToList());
            _batchRepository.Setup(x => x.GetByIdAsync(It.IsAny<int>())).ReturnsAsync(new BatchSQL());
            _batchCampaignRepository.Setup(x => x.GetPagedListByBatchId(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<int>(), It.IsAny<bool?>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>())).ReturnsAsync(BatchFactory.NewPagedResultBatchCampaignExtended());
            _batchCampaignRepository.Setup(x => x.GetListByBatchId(It.IsAny<int>())).ReturnsAsync(BatchFactory.NewPagedResultBatchCampaignExtended());
            _mapper.Setup(x => x.Map<Omega.Business.PagedResult<BatchCampaign>>(It.IsAny<Omega.Business.PagedResult<BatchCampaignConsole>>())).Returns(BatchFactory.NewPagedResultBatchCampaign());

            // act
            var result = await _campaignService.Object.GetCampaignsBatchFiltered(It.IsAny<int>(), It.IsAny<bool?>(), page, pageSize, It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>());

            // assert            
            result.Results.Should().BeOfType<List<BatchCampaign>>();
            _batchCampaignRepository.Verify(x => x.GetPagedListByBatchId(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<int>(), It.IsAny<bool?>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>()), Times.Once());
            _batchCampaignRepository.Verify(x => x.GetListByBatchId(It.IsAny<int>()), Times.Never());
        }

        [Fact]
        public async Task GetBatchsDetail_withPageNull_shouldReturnBatch()
        {
            // arrange 	
            int? page = null;

            _mapper.Setup(x => x.Map<List<CampaignEvolutionReport>>(It.IsAny<List<CampaignEvolutionSQL>>())).Returns(CampaignFactory.GetCampaignEvolutionReportList().ToList());
            _batchRepository.Setup(x => x.GetByIdAsync(It.IsAny<int>())).ReturnsAsync(new BatchSQL());
            _batchCampaignRepository.Setup(x => x.GetPagedListByBatchId(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<int>(), It.IsAny<bool?>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>())).ReturnsAsync(BatchFactory.NewPagedResultBatchCampaignExtended());
            _batchCampaignRepository.Setup(x => x.GetListByBatchId(It.IsAny<int>())).ReturnsAsync(BatchFactory.NewPagedResultBatchCampaignExtended());
            _mapper.Setup(x => x.Map<Omega.Business.PagedResult<BatchCampaign>>(It.IsAny<Omega.Business.PagedResult<BatchCampaignConsole>>())).Returns(BatchFactory.NewPagedResultBatchCampaign());

            // act
            var result = await _campaignService.Object.GetCampaignsBatchFiltered(It.IsAny<int>(), It.IsAny<bool?>(), page, It.IsAny<int?>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>());

            // assert            
            result.Results.Should().BeOfType<List<BatchCampaign>>();
            _batchCampaignRepository.Verify(x => x.GetPagedListByBatchId(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<int>(), It.IsAny<bool?>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>()), Times.Never());
            _batchCampaignRepository.Verify(x => x.GetListByBatchId(It.IsAny<int>()), Times.Once());
            _mapper.Verify(x => x.Map<Omega.Business.PagedResult<BatchCampaign>>(It.IsAny<Omega.Business.PagedResult<BatchCampaignConsole>>()), Times.Once());
        }

        [Fact]
        public async Task GetBatchsDetail_withMapException_shouldReturnException()
        {
            // arrange 				
            _mapper.Setup(x => x.Map<List<CampaignEvolutionReport>>(It.IsAny<List<CampaignEvolutionSQL>>())).Returns(CampaignFactory.GetCampaignEvolutionReportList().ToList());
            _batchRepository.Setup(x => x.GetByIdAsync(It.IsAny<int>())).ReturnsAsync(new BatchSQL());
            _batchCampaignRepository.Setup(x => x.GetPagedListByBatchId(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<int>(), It.IsAny<bool?>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>())).ReturnsAsync(BatchFactory.NewPagedResultBatchCampaignExtended());
            _batchCampaignRepository.Setup(x => x.GetListByBatchId(It.IsAny<int>())).ReturnsAsync(BatchFactory.NewPagedResultBatchCampaignExtended());
            _mapper.Setup(x => x.Map<Omega.Business.PagedResult<BatchCampaign>>(It.IsAny<Omega.Business.PagedResult<BatchCampaignConsole>>())).Throws<Exception>(); ;

            // act			
            Func<Task> act = async () =>
            {
                await _campaignService.Object.GetCampaignsBatchFiltered(It.IsAny<int>(), It.IsAny<bool?>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>());
            };

            // assert			
            await act.Should().ThrowAsync<Exception>();


            // arrange 							
            _mapper.Setup(x => x.Map<Omega.Business.PagedResult<BatchCampaign>>(It.IsAny<Omega.Business.PagedResult<BatchCampaignConsole>>())).Throws<AutoMapperMappingException>(); ;

            // act			
            act = async () =>
            {
                await _campaignService.Object.GetCampaignsBatchFiltered(It.IsAny<int>(), It.IsAny<bool?>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>());
            };

            // assert			
            await act.Should().ThrowAsync<AutoMapperMappingException>();
        }

        [Fact]
        public async Task GetBatchCampaigns_withParams_shouldReturnBatch()
        {
            // arrange 					
            _batchCampaignRepository.Setup(x => x.GetCampaignBatch(It.IsAny<int>(), It.IsAny<int>())).ReturnsAsync(new BatchCampaignSQL());
            _mapper.Setup(x => x.Map<BatchCampaign>(It.IsAny<BatchCampaignSQL>())).Returns(new BatchCampaign());


            // act
            var result = await _campaignService.Object.GetBatchCampaign(It.IsAny<int>(), It.IsAny<int>());

            // assert            
            result.Should().BeOfType<BatchCampaign>();
        }

        [Fact]
        public async Task GetBatchCampaigns_withExceptionThrown_shouldReturnException()
        {
            // arrange 					
            _batchCampaignRepository.Setup(x => x.GetCampaignBatch(It.IsAny<int>(), It.IsAny<int>())).Throws<Exception>();

            // act			
            Func<Task> act = async () =>
            {
                await _campaignService.Object.GetBatchCampaign(It.IsAny<int>(), It.IsAny<int>());
            };

            // assert			
            await act.Should().ThrowAsync<Exception>();


            // arrange 					
            _batchCampaignRepository.Setup(x => x.GetCampaignBatch(It.IsAny<int>(), It.IsAny<int>())).ReturnsAsync(new BatchCampaignSQL());
            _mapper.Setup(x => x.Map<BatchCampaign>(It.IsAny<BatchCampaignSQL>())).Throws<Exception>();

            // act			
            act = async () =>
            {
                await _campaignService.Object.GetBatchCampaign(It.IsAny<int>(), It.IsAny<int>());
            };

            // assert			
            await act.Should().ThrowAsync<Exception>();


            // arrange 		
            _batchCampaignRepository.Setup(x => x.GetCampaignBatch(It.IsAny<int>(), It.IsAny<int>())).ReturnsAsync(new BatchCampaignSQL());
            _mapper.Setup(x => x.Map<BatchCampaign>(It.IsAny<BatchCampaignSQL>())).Throws<AutoMapperMappingException>();

            // act			
            act = async () =>
            {
                await _campaignService.Object.GetBatchCampaign(It.IsAny<int>(), It.IsAny<int>());
            };

            // assert			
            await act.Should().ThrowAsync<AutoMapperMappingException>();
        }

        [Fact]
        public async Task GetBatchCampaign_withParams_shouldReturnBatchCampaign()
        {
            // arrange 		
            _batchCampaignRepository.Setup(x => x.GetCampaignBatch(It.IsAny<int>(), It.IsAny<int>())).ReturnsAsync(new BatchCampaignSQL());
            _mapper.Setup(x => x.Map<BatchCampaign>(It.IsAny<BatchCampaignSQL>())).Returns(new BatchCampaign());

            // act
            var result = await _campaignService.Object.GetBatchCampaign(It.IsAny<int>(), It.IsAny<int>());

            // assert            
            result.Should().BeOfType<BatchCampaign>();
        }

        [Fact]
        public async Task GetBatchCampaign_withExceptionThrown_shouldReturnException()
        {
            // arrange 		
            _batchCampaignRepository.Setup(x => x.GetCampaignBatch(It.IsAny<int>(), It.IsAny<int>())).Throws<Exception>();

            // act			
            Func<Task> act = async () =>
            {
                await _campaignService.Object.GetBatchCampaign(It.IsAny<int>(), It.IsAny<int>());
            };

            // assert			
            await act.Should().ThrowAsync<Exception>();


            // arrange 		
            _batchCampaignRepository.Setup(x => x.GetCampaignBatch(It.IsAny<int>(), It.IsAny<int>())).ReturnsAsync(new BatchCampaignSQL());
            _mapper.Setup(x => x.Map<BatchCampaign>(It.IsAny<BatchCampaignSQL>())).Throws<Exception>();

            // act			
            act = async () =>
            {
                await _campaignService.Object.GetBatchCampaign(It.IsAny<int>(), It.IsAny<int>());
            };

            // assert			
            await act.Should().ThrowAsync<Exception>();


            // arrange 		
            _batchCampaignRepository.Setup(x => x.GetCampaignBatch(It.IsAny<int>(), It.IsAny<int>())).ReturnsAsync(new BatchCampaignSQL());
            _mapper.Setup(x => x.Map<BatchCampaign>(It.IsAny<BatchCampaignSQL>())).Throws<AutoMapperMappingException>();

            // act			
            act = async () =>
            {
                await _campaignService.Object.GetBatchCampaign(It.IsAny<int>(), It.IsAny<int>());
            };

            // assert			
            await act.Should().ThrowAsync<AutoMapperMappingException>();
        }

        [Fact]
        public async Task GetEntityEvolution_withParams_shouldReturnListEvolution()
        {
            // arrange 		
            _entityEvolutionRepository.Setup(x => x.GetEntityEvolution(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<int?>(), It.IsAny<int?>())).ReturnsAsync(new List<EvolutionSQL>() { new EvolutionSQL() });
            _mapper.Setup(x => x.Map<List<Evolution>>(It.IsAny<List<EvolutionSQL>>())).Returns(new List<Evolution>() { new Evolution() });

            // act
            var result = await _campaignService.Object.GetEntityEvolution(It.IsAny<int>(), It.IsAny<int>());

            // assert            
            result.Should().HaveCount(1, "Evolution list");
        }

        [Fact]
        public async Task GetEntityEvolution_withExceptionThrown_shouldReturnException()
        {
            // arrange 		
            _entityEvolutionRepository.Setup(x => x.GetEntityEvolution(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<int?>(), It.IsAny<int?>())).Throws<Exception>();

            // act			
            Func<Task> act = async () =>
            {
                await _campaignService.Object.GetEntityEvolution(It.IsAny<int>(), It.IsAny<int>());
            };

            // assert			
            await act.Should().ThrowAsync<Exception>();


            // arrange 		
            _entityEvolutionRepository.Setup(x => x.GetEntityEvolution(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<int?>(), It.IsAny<int?>())).ReturnsAsync(new List<EvolutionSQL>() { new EvolutionSQL() });
            _mapper.Setup(x => x.Map<List<Evolution>>(It.IsAny<List<EvolutionSQL>>())).Throws<Exception>();

            // act			
            act = async () =>
            {
                await _campaignService.Object.GetEntityEvolution(It.IsAny<int>(), It.IsAny<int>());
            };

            // assert			
            await act.Should().ThrowAsync<Exception>();


            // arrange 		
            _entityEvolutionRepository.Setup(x => x.GetEntityEvolution(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<int?>(), It.IsAny<int?>())).ReturnsAsync(new List<EvolutionSQL>() { new EvolutionSQL() });
            _mapper.Setup(x => x.Map<List<Evolution>>(It.IsAny<List<EvolutionSQL>>())).Throws<AutoMapperMappingException>();

            // act			
            act = async () =>
            {
                await _campaignService.Object.GetEntityEvolution(It.IsAny<int>(), It.IsAny<int>());
            };

            // assert			
            await act.Should().ThrowAsync<AutoMapperMappingException>();
        }

        [Fact]
        public async Task GetEntityEvolutionByCampaignsAndGroups_withParams_shouldReturnListEvolution()
        {
            // arrange 		
            _entityEvolutionRepository.Setup(x => x.GetEntityEvolutionByCampaignsAndGroups(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<int?>())).ReturnsAsync(new PagedResult<EvolutionSQL> { Results = new List<EvolutionSQL>() { new EvolutionSQL() } });
            _mapper.Setup(x => x.Map<PagedResult<Evolution>>(It.IsAny<PagedResult<EvolutionSQL>>())).Returns(new PagedResult<Evolution>() { Results = new List<Evolution>() { new Evolution() } });

            // act
            var result = await _campaignService.Object.GetEntityEvolutionByCampaignsAndGroups(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<int?>());

            // assert            
            result.Results.Should().HaveCount(1, "Evolution list");
        }

        [Fact]
        public async Task GetEntityEvolutionByCampaignsAndGroups_withExceptionThrown_shouldReturnException()
        {
            // arrange 					
            _entityEvolutionRepository.Setup(x => x.GetEntityEvolutionByCampaignsAndGroups(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<int?>())).Throws<Exception>();

            // act			
            Func<Task> act = async () =>
            {
                await _campaignService.Object.GetEntityEvolutionByCampaignsAndGroups(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<int?>());
            };

            // assert			
            await act.Should().ThrowAsync<Exception>();


            // arrange 		
            _entityEvolutionRepository.Setup(x => x.GetEntityEvolutionByCampaignsAndGroups(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<int?>())).ReturnsAsync(new PagedResult<EvolutionSQL> { Results = new List<EvolutionSQL>() { new EvolutionSQL() } });
            _mapper.Setup(x => x.Map<PagedResult<Evolution>>(It.IsAny<PagedResult<EvolutionSQL>>())).Throws<Exception>();

            // act			
            act = async () =>
            {
                await _campaignService.Object.GetEntityEvolutionByCampaignsAndGroups(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<int?>());
            };

            // assert			
            await act.Should().ThrowAsync<Exception>();


            // arrange 		
            _entityEvolutionRepository.Setup(x => x.GetEntityEvolutionByCampaignsAndGroups(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<int?>())).ReturnsAsync(new PagedResult<EvolutionSQL> { Results = new List<EvolutionSQL>() { new EvolutionSQL() } });
            _mapper.Setup(x => x.Map<PagedResult<Evolution>>(It.IsAny<PagedResult<EvolutionSQL>>())).Throws<AutoMapperMappingException>();

            // act			
            act = async () =>
            {
                await _campaignService.Object.GetEntityEvolutionByCampaignsAndGroups(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<int?>());
            };

            // assert			
            await act.Should().ThrowAsync<AutoMapperMappingException>();
        }

        [Fact]
        public async Task GetCampaignsOutOfStock_withParams_shouldReturnListEvolutionAsync()
        {
            // arrange 		
            _campaignRepository.Setup(x => x.GetCampaignsOutOfStock()).ReturnsAsync(new List<CampaignLiteInfoSQL>() { new CampaignLiteInfoSQL() });
            _mapper.Setup(x => x.Map<List<CampaignLiteInfo>>(It.IsAny<List<CampaignLiteInfoSQL>>())).Returns(new List<CampaignLiteInfo>() { new CampaignLiteInfo() });

            // act
            var result = await _campaignService.Object.GetCampaignsOutOfStock();

            // assert            
            result.Should().HaveCount(1, "CampaignLiteInfo list");
        }

        [Fact]
        public void GetCampaignsOutOfStock_withExceptionThrown_shouldReturnException()
        {
            // arrange 								
            _campaignRepository.Setup(x => x.GetCampaignsOutOfStock()).Throws<Exception>();

            // act			
            Func<Task> act = async () => await _campaignService.Object.GetCampaignsOutOfStock();

            // assert			
            act.Should().ThrowAsync<Exception>();


            // arrange 		
            _campaignRepository.Setup(x => x.GetCampaignsOutOfStock()).ReturnsAsync(new List<CampaignLiteInfoSQL>() { new CampaignLiteInfoSQL() });
            _mapper.Setup(x => x.Map<List<CampaignLiteInfo>>(It.IsAny<List<CampaignLiteInfoSQL>>())).Throws<Exception>();

            // act			
            act = async () => await _campaignService.Object.GetCampaignsOutOfStock();

            // assert			
            act.Should().ThrowAsync<Exception>();


            // arrange 		
            _campaignRepository.Setup(x => x.GetCampaignsOutOfStock()).ReturnsAsync(new List<CampaignLiteInfoSQL>() { new CampaignLiteInfoSQL() });
            _mapper.Setup(x => x.Map<List<CampaignLiteInfo>>(It.IsAny<List<CampaignLiteInfoSQL>>())).Throws<AutoMapperMappingException>();

            // act			
            act = async () => await _campaignService.Object.GetCampaignsOutOfStock();

            // assert			
            act.Should().ThrowAsync<AutoMapperMappingException>();
        }

        [Fact]
        public async Task GetCampaignsWithGroupExternalIdErrors_withParams_shouldReturnCampaignLiteInfoListAsync()
        {
            // arrange 		
            _campaignRepository.Setup(x => x.GetCampaignsWithGroupExternalIdErrors()).ReturnsAsync(new List<CampaignLiteInfoSQL>() { new CampaignLiteInfoSQL() });
            _mapper.Setup(x => x.Map<List<CampaignLiteInfo>>(It.IsAny<List<CampaignLiteInfoSQL>>())).Returns(new List<CampaignLiteInfo>() { new CampaignLiteInfo() });

            // act
            var result = await _campaignService.Object.GetCampaignsWithGroupExternalIdErrors();

            // assert            
            result.Should().HaveCount(1, "CampaignLiteInfo list");
        }

        [Fact]
        public void GetCampaignsWithGroupExternalIdErrors_withExceptionThrown_shouldReturnException()
        {
            // arrange 								
            _campaignRepository.Setup(x => x.GetCampaignsWithGroupExternalIdErrors()).Throws<Exception>();

            // act			
            Func<Task> act = async () => await _campaignService.Object.GetCampaignsWithGroupExternalIdErrors();

            // assert			
            act.Should().ThrowAsync<Exception>();


            // arrange 		
            _campaignRepository.Setup(x => x.GetCampaignsWithGroupExternalIdErrors()).ReturnsAsync(new List<CampaignLiteInfoSQL>() { new CampaignLiteInfoSQL() });
            _mapper.Setup(x => x.Map<List<CampaignLiteInfo>>(It.IsAny<List<CampaignLiteInfoSQL>>())).Throws<Exception>();

            // act			
            act = async () => await _campaignService.Object.GetCampaignsWithGroupExternalIdErrors();

            // assert			
            act.Should().ThrowAsync<Exception>();


            // arrange 		
            _campaignRepository.Setup(x => x.GetCampaignsWithGroupExternalIdErrors()).ReturnsAsync(new List<CampaignLiteInfoSQL>() { new CampaignLiteInfoSQL() });
            _mapper.Setup(x => x.Map<List<CampaignLiteInfo>>(It.IsAny<List<CampaignLiteInfoSQL>>())).Throws<AutoMapperMappingException>();

            // act			
            act = async () => await _campaignService.Object.GetCampaignsWithGroupExternalIdErrors();

            // assert			
            act.Should().ThrowAsync<AutoMapperMappingException>();
        }

        [Fact]
        public void GetCampaignMarketplace_withParams_shouldReturnCampaignLiteInfoList()
        {
            // arrange 		
            _campaignRepository.Setup(x => x.GetCampaignMarketplaceInfo(It.IsAny<string>(), It.IsAny<string>())).Returns(new CampaignMarketplaceInfo());
            _mapper.Setup(x => x.Map<Ald.OmegaAdmin.Business.Model.CampaignMarketplace>(It.IsAny<CampaignMarketplaceInfo>())).Returns(new Ald.OmegaAdmin.Business.Model.CampaignMarketplace());

            // act
            var result = _campaignService.Object.GetCampaignMarketplace(It.IsAny<string>(), It.IsAny<string>());

            // assert            
            result.Should().BeOfType<Ald.OmegaAdmin.Business.Model.CampaignMarketplace>();
        }

        [Fact]
        public void GetCampaignMarketplace_withExceptionThrown_shouldReturnException()
        {
            // arrange 											
            _campaignRepository.Setup(x => x.GetCampaignMarketplaceInfo(It.IsAny<string>(), It.IsAny<string>())).Throws<Exception>();

            // act			
            Action act = () =>
            {
                _campaignService.Object.GetCampaignMarketplace(It.IsAny<string>(), It.IsAny<string>());
            };

            // assert			
            act.Should().Throw<Exception>();


            // arrange 		
            _campaignRepository.Setup(x => x.GetCampaignMarketplaceInfo(It.IsAny<string>(), It.IsAny<string>())).Returns(new CampaignMarketplaceInfo());
            _mapper.Setup(x => x.Map<Ald.OmegaAdmin.Business.Model.CampaignMarketplace>(It.IsAny<CampaignMarketplaceInfo>())).Throws<Exception>();

            // act			
            act = () =>
            {
                _campaignService.Object.GetCampaignMarketplace(It.IsAny<string>(), It.IsAny<string>());
            };

            // assert			
            act.Should().Throw<Exception>();


            // arrange 		
            _campaignRepository.Setup(x => x.GetCampaignMarketplaceInfo(It.IsAny<string>(), It.IsAny<string>())).Returns(new CampaignMarketplaceInfo());
            _mapper.Setup(x => x.Map<Ald.OmegaAdmin.Business.Model.CampaignMarketplace>(It.IsAny<CampaignMarketplaceInfo>())).Throws<AutoMapperMappingException>();

            // act			
            act = () =>
            {
                _campaignService.Object.GetCampaignMarketplace(It.IsAny<string>(), It.IsAny<string>());
            };

            // assert			
            act.Should().Throw<AutoMapperMappingException>();
        }

        [Fact]
        public async Task GetOffer_withParams_shouldReturnCampaignOfferSQL()
        {
            // arrange
            string campaignOmegaId = "1234";
            string quoteId = "AL83743";
            CampaignOfferSQL campaignOfferSQL = new CampaignOfferSQL()
            {
                Campaign = CampaignFactory.NewCampaign()
            };
            _campaignOfferRepository.Setup(x => x.GetCampaignOfferByQuoteId(It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync(campaignOfferSQL);

            // act			
            var result = await _campaignService.Object.GetOffer(quoteId, campaignOmegaId);

            // assert            
            result.Should().BeOfType<CampaignOfferSQL>();
        }

        [Fact]
        public async Task GetOffer_withOmegaIdNotEqualToCampaignOmegaId_shouldReturnNull()
        {
            // arrange
            string campaignOmegaId = "123";
            string quoteId = "AL83743";
            CampaignOfferSQL campaignOfferSQL = new CampaignOfferSQL()
            {
                Campaign = CampaignFactory.NewCampaign()
            };
            _campaignOfferRepository.Setup(x => x.GetCampaignOfferByQuoteId(It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync(campaignOfferSQL);

            // act			
            var result = await _campaignService.Object.GetOffer(quoteId, campaignOmegaId);

            // assert            
            result.Should().BeNull();
        }

        [Fact]
        public async Task GetOffer_withParams_shouldReturnArgumentNullException()
        {
            // arrange			
            string campaignOmegaId = null;
            string quoteId = null;

            // act
            Func<Task> result = async () => await _campaignService.Object.GetOffer(quoteId, campaignOmegaId);

            // assert            
            await result.Should().ThrowAsync<ArgumentNullException>();

            // arrange			
            campaignOmegaId = "123";
            quoteId = null;

            // act
            result = async () => await _campaignService.Object.GetOffer(campaignOmegaId, quoteId);

            // assert            
            await result.Should().ThrowAsync<ArgumentNullException>();

            // arrange			
            campaignOmegaId = null;
            quoteId = "AL83743";

            // act
            result = async () => await _campaignService.Object.GetOffer(campaignOmegaId, quoteId);

            // assert            
            await result.Should().ThrowAsync<ArgumentNullException>();
        }

        [Fact]
        public async Task GetCampaignOffersByCampaignId_withCampaignOmegaId_shouldReturnCampaignOfferSQL()
        {
            // arrange
            string campaignOmegaId = "123";
            List<CampaignOfferSQL> campaignOfferSQLList = new List<CampaignOfferSQL>() { new CampaignOfferSQL() };

            _campaignOfferRepository.Setup(x => x.GetCampaignOffersByCampaignId(It.IsAny<string>())).ReturnsAsync(campaignOfferSQLList);

            // act			
            var result = await _campaignService.Object.GetCampaignOffersByCampaignId(campaignOmegaId);

            // assert            
            result.Should().HaveCount(campaignOfferSQLList.Count, "Return a campaign offer list");
        }

        [Fact]
        public async Task UpdateCampaignMarketplaceStatus_withParams_shouldReturnTask()
        {
            // arrange	
            string id = "123";
            string marketplaceId = "LDA";
            string status = "created";
            string user = "user";

            _campaignRepository.Setup(x => x.UpdateCampaignMarketplaceStatus(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns(Task.CompletedTask);

            // act			
            Func<Task> result = async () => await _campaignService.Object.UpdateCampaignMarketplaceStatus(id, marketplaceId, status, user);

            // assert            
            await result.Should().NotThrowAsync<Exception>();
        }

        [Fact]
        public async Task UpdateCampaignMarketplaceStatus_withException_shouldReturnException()
        {
            // arrange	
            string id = "123";
            string marketplaceId = "LDA";
            string status = "created";
            string user = "user";

            _campaignRepository.Setup(x => x.UpdateCampaignMarketplaceStatus(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Throws<Exception>();

            // act			
            Func<Task> result = async () => await _campaignService.Object.UpdateCampaignMarketplaceStatus(id, marketplaceId, status, user);

            // assert            
            await result.Should().ThrowAsync<Exception>();
        }

        [Theory]
        [InlineData(null, "LDA", "created", "user")]
        [InlineData("123", null, "created", "user")]
        [InlineData("123", "LDA", null, "user")]
        [InlineData("123", "LDA", "created", null)]
        [InlineData(null, null, null, null)]
        public async Task UpdateCampaignMarketplaceStatus_withNullParams_shouldReturnArgumentNullException(string id, string marketplaceId, string status, string user)
        {
            // act			
            Func<Task> result = async () => await _campaignService.Object.UpdateCampaignMarketplaceStatus(id, marketplaceId, status, user);

            // assert            
            await result.Should().ThrowAsync<ArgumentNullException>();
        }

        [Fact]
        public void FillCampaignDetails_withParams_shouldReturnCampaignDetail()
        {
            // arrange		
            var cg = new CampaignGroupSQL();
            cg.AddCountryDelegation(new CountryDelegationSQL() { Id = 1 }, "Published", null);
            cg.CampaignGroupCountryDelegation.ElementAt(0).PublicationDate = DateTime.Now;
            var stock = new StockCampaignSQL(new CampaignSQL() { Id = 1 }, 23, DateTime.Now, 23);
            var country = new CountrySQL();
            CampaignSQL campaignSQL = new CampaignSQL("1234", 1, null, country: country, campaignGroup: cg, InfrastructureConstants.EUR)
            {
                CreationDate = DateTime.Now,
            };

            campaignSQL.SetValidationStatus(CampaignStatus.Created.ToString());
            RepositoryCosmosDB.Models.Campaign campaignCosmos = new RepositoryCosmosDB.Models.Campaign();

            _mapper.Setup(x => x.Map<CampaignDetail>(It.IsAny<RepositoryCosmosDB.Models.Campaign>())).Returns(new CampaignDetail());

            // act			
            var result = _campaignService.Object.FillCampaignDetails(campaignSQL, campaignCosmos);

            // assert            
            result.Should().BeOfType(typeof(CampaignDetail));
        }

        [Fact]
        public void FillCampaignDetails_withException_shouldReturnException()
        {
            // arrange					
            CampaignSQL campaignSQL = new CampaignSQL();
            RepositoryCosmosDB.Models.Campaign campaignCosmos = new RepositoryCosmosDB.Models.Campaign();

            _mapper.Setup(x => x.Map<CampaignDetail>(It.IsAny<RepositoryCosmosDB.Models.Campaign>())).Throws<Exception>();

            // act			
            Action result = () => _campaignService.Object.FillCampaignDetails(campaignSQL, campaignCosmos);

            // assert            
            result.Should().Throw<Exception>();

            // arrange
            _mapper.Setup(x => x.Map<CampaignDetail>(It.IsAny<RepositoryCosmosDB.Models.Campaign>())).Throws<AutoMapperMappingException>();

            // act			
            result = () => _campaignService.Object.FillCampaignDetails(campaignSQL, campaignCosmos);

            // assert            
            result.Should().Throw<AutoMapperMappingException>();

            // arrange		
            CampaignSQL campaignSQLwithWrongValidationStatus = new CampaignSQL();
            campaignSQLwithWrongValidationStatus.SetValidationStatus("error");

            _mapper.Setup(x => x.Map<CampaignDetail>(It.IsAny<RepositoryCosmosDB.Models.Campaign>())).Returns(new CampaignDetail());

            // act			
            result = () => _campaignService.Object.FillCampaignDetails(campaignSQLwithWrongValidationStatus, campaignCosmos);

            // assert            
            result.Should().Throw<Exception>();
        }

        [Fact]
        public void FillCampaignDetails_withNullParams_shouldReturnNull()
        {
            // arrange		
            CampaignSQL campaignSQLNull = null;
            RepositoryCosmosDB.Models.Campaign campaignCosmosNull = null;

            // act			
            var result = _campaignService.Object.FillCampaignDetails(campaignSQLNull, campaignCosmosNull);

            // assert            
            result.Should().BeNull();


            // arrange		
            CampaignSQL campaignSQL = new CampaignSQL();
            RepositoryCosmosDB.Models.Campaign campaignCosmos = new RepositoryCosmosDB.Models.Campaign();
            CampaignDetail campaignDetailNull = null;

            _mapper.Setup(x => x.Map<CampaignDetail>(It.IsAny<RepositoryCosmosDB.Models.Campaign>())).Returns(campaignDetailNull);

            // act			
            result = _campaignService.Object.FillCampaignDetails(campaignSQL, campaignCosmos);

            // assert            
            result.Should().BeNull();
        }
    }
}

Teniendo en cuenta los tests que ya hay y la configuración del archivo de tests L0, Me ayudas a hacer tests para el método RetryRequestsErrored?