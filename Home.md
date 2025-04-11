Tengo esta clase de tests:

using Ald.Omega.PlasmaLogger.Interfaces;
using Ald.OmegaAdmin.Business.Base.Enums;
using Ald.OmegaAdmin.Business.Model;
using AutoMapper;
using FluentAssertions;
using Infraestructure.Enums;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Moq;
using Omega.Business;
using Omega.Business.Base.Enums;
using OmegaAdminAPI.Controllers;
using OmegaAdminAPI.Interfaces;
using OmegaAdminAPI.Services;
using PartnerCommunicator.Abstractions.Enums;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Security.Claims;
using System.Threading.Tasks;
using Xunit;
using static Infrastructure.InfrastructureConstants;
using static OmegaAdminAPI.Services.CampaignService;

namespace OmegaAdminAPI.Tests.Controllers
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class CampaignsControllerTest_L0
    {
        public readonly Mock<IMapper> mapper;
        public readonly Mock<IOwnerService> ownerService;
        public readonly Mock<IPlasmaLogger> plasmaLogger;
        public readonly Mock<ICampaignService> campaignService;
		public readonly Mock<ICountryAccess> countryAccess;
		public readonly Mock<ICampaignCosmosDBServices> campaignCosmosService;
		 

		private readonly Mock<CampaignsController> campaignsController;
        private readonly List<Campaign> campaignsListWithoutItems = new List<Campaign>();
        private readonly List<Campaign> campaignsListWithItems = new List<Campaign> { new Campaign(), new Campaign() };
        private readonly Omega.Business.PagedResult<CampaignEvolution> pagedCampaignsWithElements = new Omega.Business.PagedResult<CampaignEvolution>();
        private readonly CampaignModificationBase campaignModificationObjectForStatus = new CampaignModificationBase()
        {
            Data = "data",
            DataType = CampaignModificationDataTypeEnum.CampaignStatus,
            Date = DateTime.Now,
            UserName = "test"
        };
        private readonly CampaignModificationBase campaignModificationObjectForMkStatus = new CampaignModificationBase
        {
            Data = "data",
            DataType = CampaignModificationDataTypeEnum.MarketplaceStatus,
            Date = DateTime.Now,
            UserName = "test"
        };


        public CampaignsControllerTest_L0()
        {
            mapper = new Mock<IMapper>();
            campaignService = new Mock<ICampaignService>();
            countryAccess = new Mock<ICountryAccess>();
			ownerService = new Mock<IOwnerService>();
            plasmaLogger = new Mock<IPlasmaLogger>();
            campaignCosmosService = new Mock<ICampaignCosmosDBServices>();
            pagedCampaignsWithElements.Results.Add(new CampaignEvolution());
            campaignsController = GetMockCampaignsControllerDefault();
        }

        [Fact]
        public async Task ListCampaignsForConsoleHome_WithoutProblems_ShouldReturnOkOrNoContent()
        {
            //Arrange	
            campaignService.Setup(x => x.GetCampaignsForConsoleHome()).ReturnsAsync(campaignsListWithItems);
            //Act
            var result1 = await campaignsController.Object.ListCampaignsForConsoleHome();
            //Assert 
            result1.Should().BeEquivalentTo(campaignsController.Object.Ok(), "ok");

            //Arrange	
            campaignService.Setup(x => x.GetCampaignsForConsoleHome()).ReturnsAsync(campaignsListWithoutItems);
            //Act
            var result2 = await campaignsController.Object.ListCampaignsForConsoleHome();
            //Assert 
            result2.Should().BeEquivalentTo(campaignsController.Object.NoContent(), "ok, no content");

            //Arrange	
            campaignService.Setup(x => x.GetCampaignsForConsoleHome()).ReturnsAsync((List<Campaign>)null);
            //Act
            var result3 = await campaignsController.Object.ListCampaignsForConsoleHome();
            //Assert 
            result3.Should().BeEquivalentTo(campaignsController.Object.NoContent(), "ok, no content");
        }

        [Fact]
        public void GetCampaignParents_WithCampaignServiceThrowingException_ShouldReturnStatusCode500()
        {
            //Arrange	
            campaignService.Setup(x => x.GetCampaignsForConsoleHome()).Throws<Exception>();
            //Act
            Func<Task> act = async () => await campaignsController.Object.ListCampaignsForConsoleHome();
            //Assert 
            act.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public async Task ListCampaigns_WithoutProblems_ShouldReturnOkOrNoContent()
        {
            //Arrange	
            SetupListCampaignsInCampaignService(new Omega.Business.PagedResult<CampaignEvolution>());
            //Act
            var result1 = await CallListCampaignsInController(It.IsAny<string>());
            //Assert 
            result1.Should().BeEquivalentTo(campaignsController.Object.NoContent(), "ok, no content");

            //Arrange	
            SetupListCampaignsInCampaignService(pagedCampaignsWithElements);
            //Act
            var result2 = await CallListCampaignsInController(It.IsAny<string>());
            //Assert 
            result2.Should().BeEquivalentTo(campaignsController.Object.Ok(), "ok");

            //Arrange	
            SetupListCampaignsInCampaignService(pagedCampaignsWithElements);
            //Act
            var result3 = await CallListCampaignsInController(SelectTextOptions.ALL.ToString());
            //Assert 
            result3.Should().BeEquivalentTo(campaignsController.Object.Ok(), "ok");
        }

        [Fact]
        public void ListCampaigns_WithCampaignParentServiceThrowingException_ShouldReturnStatusCode500()
        {
            //Arrange	
            campaignService
                .Setup(x => x.GetCampaignsEvolution(It.IsAny<string>(), It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(),
                    It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(),
                    It.IsAny<string>(), It.IsAny<bool?>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>(), It.IsAny<string>(),
                    It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<bool?>(), It.IsAny<StockOperator?>(), It.IsAny<StockOperator?>(), It.IsAny<string>(), It.IsAny<string>()))
                .Throws<Exception>();
            //Act
            Func<Task> act = async () => await CallListCampaignsInController(It.IsAny<string>());
            //Assert 
            act.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public async Task GetCampaign_WithoutProblems_ShouldReturnOkOrNoContent()
        {
            //Arrange	
            campaignService.Setup(x => x.GetCampaignEvolutionDetail(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync(new Campaign());
            campaignCosmosService.Setup(x => x.GetCampaignCarData(It.IsAny<string>())).Returns(new RepositoryCosmosDB.Models.CampaignCarData());
            //Act
            var result1 = await campaignsController.Object.GetCampaign(It.IsAny<string>(), It.IsAny<string>(), true);
            //Assert 
            result1.Should().BeEquivalentTo(campaignsController.Object.Ok(), "ok");

            //Arrange	
            campaignService.Setup(x => x.GetCampaignEvolutionDetail(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync(new Campaign());
            campaignCosmosService.Setup(x => x.GetCampaignCarData(It.IsAny<string>())).Returns(new RepositoryCosmosDB.Models.CampaignCarData());
            //Act
            var result2 = await campaignsController.Object.GetCampaign(It.IsAny<string>(), "aaa", false);
            //Assert 
            result2.Should().BeEquivalentTo(campaignsController.Object.BadRequest(), "bad request, id is not int");

            //Arrange	
            campaignService.Setup(x => x.GetCampaignEvolutionDetail(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync((Campaign)null);
            campaignCosmosService.Setup(x => x.GetCampaignCarData(It.IsAny<string>())).Returns(new RepositoryCosmosDB.Models.CampaignCarData());
            //Act
            var result3 = await campaignsController.Object.GetCampaign(It.IsAny<string>(), It.IsAny<string>(), true);
            //Assert 
            result3.Should().BeEquivalentTo(campaignsController.Object.NotFound(), "not found");

        }

        [Fact]
        public void GetCampaign_WithCampaignServiceOrCampaignCosmosServiceThrowingException_ShouldReturnStatusCode500()
        {
            //Arrange	
            campaignService.Setup(x => x.GetCampaignEvolutionDetail(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>())).Throws<Exception>();
            campaignCosmosService.Setup(x => x.GetCampaignCarData(It.IsAny<string>())).Returns(new RepositoryCosmosDB.Models.CampaignCarData());
            //Act
            Func<Task> act = async () => await campaignsController.Object.GetCampaign(It.IsAny<string>(), It.IsAny<string>(), true);
            //Assert 
            act.Should().ThrowAsync<Exception>();

            //Arrange	
            campaignService.Setup(x => x.GetCampaignEvolutionDetail(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>())).ReturnsAsync(new Campaign());
            campaignCosmosService.Setup(x => x.GetCampaignCarData(It.IsAny<string>())).Throws<Exception>();
            //Act
            act = async () => await campaignsController.Object.GetCampaign(It.IsAny<string>(), It.IsAny<string>(), true);
            //Assert 
            act.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public async Task PatchStatus_WithoutProblems_ShouldReturnOkOrNoContent()
        {
            //Arrange	
            campaignService.Setup(x => x.UpdateCampaignStatus(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>()));
            //Act
            var result = await campaignsController.Object.PatchStatus(It.IsAny<int?>(), campaignModificationObjectForStatus);
            //Assert 
            result.Should().BeEquivalentTo(campaignsController.Object.NoContent(), "ok, no content");
        }

        [Fact]
        public async Task PatchStatus_WithNotCorrectModificationObject_ShouldReturnBadRequest()
        {
            //Arrange	
            campaignService.Setup(x => x.UpdateCampaignStatus(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>()));
            //Act
            var result = await campaignsController.Object.PatchStatus(It.IsAny<int?>(), campaignModificationObjectForMkStatus);
            //Assert 
            result.Should().BeEquivalentTo(campaignsController.Object.BadRequest("DataType not valid"), "bad request for unexpected data type");
        }

        [Fact]
        public void PatchStatus_WithCampaignServiceThrowingException_ShouldReturnStatusCode500()
        {
            //Arrange	
            campaignService.Setup(x => x.UpdateCampaignStatus(It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>())).Throws<Exception>();
            //Act
            Func<Task> act = async () => await campaignsController.Object.PatchStatus(It.IsAny<int?>(), campaignModificationObjectForStatus);
            //Assert 
            act.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public async Task GetDefaultEntityEvolutions_WithCorrectParameters_ShouldReturnOK()
        {
            //Arrange	
            campaignService.Setup(x => x.GetEntityEvolutionByCampaignsAndGroups(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<int?>())).ReturnsAsync(new PagedResult<Evolution>()
            {
                Results = new List<Evolution>() { new Evolution()},
                PageSize = 10
            }); 
            //Act
            var result = await campaignsController.Object.GetDefaultEntityEvolutions(1, 1, It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<int?>());
            //Assert 
            result.Should().BeEquivalentTo(campaignsController.Object.Ok(), "ok");
        }
        [Fact]
        public async Task GetDefaultEntityEvolutions_WithNotCorrectModificationObject_ShouldReturnBadRequest()
        {
            //Arrange	
            campaignService.Setup(x => x.GetEntityEvolutionByCampaignsAndGroups(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<int?>())).ReturnsAsync((PagedResult<Evolution>)null); ;
            //Act
            var result = await campaignsController.Object.GetDefaultEntityEvolutions(1, 1, It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<int?>());
            //Assert 
            result.Should().BeEquivalentTo(campaignsController.Object.NotFound(), "not found");
        }

        [Fact]
        public void GetDefaultEntityEvolutions_WithCampaignServiceThrowingException_ShouldReturnStatusCode500()
        {
            //Arrange	
            campaignService.Setup(x => x.GetEntityEvolutionByCampaignsAndGroups(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<int?>())).Throws<Exception>();
            //Act
            Func<Task> act = async () => await campaignsController.Object.GetDefaultEntityEvolutions(It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<int?>());
            //Assert 
            act.Should().ThrowAsync<Exception>();
        }

        [Fact]
        public async Task ForceCloseOperation_WithCorrectParameters_ShouldReturnNoContent()
        {
            //Arrange	
            campaignService.Setup(x => x.UncheckCampingGroupSold(5)).ReturnsAsync(true);
            //Act
            var result = await campaignsController.Object.ForceCloseOperation(5);
            //Assert 
            result.Should().BeEquivalentTo(campaignsController.Object.NoContent(), "no content");
        }
        [Fact]
        public async Task ForceCloseOperation_WithServiceReturningNull_ShouldReturnNotFound()
        {
            //Arrange	
            campaignService.Setup(x => x.UncheckCampingGroupSold(It.IsAny<int>())).ReturnsAsync((bool?)null);
            //Act
            var result = await campaignsController.Object.ForceCloseOperation(5);
            //Assert 
            result.Should().BeEquivalentTo(campaignsController.Object.NotFound(), "not found");
        }

        [Fact]
        public async Task ForceCloseOperation_WithCampaignServiceReturningFalse_Conflict()
        {
            //Arrange	
            campaignService.Setup(x => x.UncheckCampingGroupSold(It.IsAny<int>())).ReturnsAsync(false);
            //Act
            var result = await campaignsController.Object.ForceCloseOperation(5);
            //Assert 
            result.Should().BeEquivalentTo(campaignsController.Object.Conflict(), "conflict");
        }

        private Mock<CampaignsController> GetMockCampaignsControllerDefault()
        {
			countryAccess.Setup(p => p.WithAccess(It.IsAny<string>(), It.IsAny<ClaimsPrincipal>())).Returns(true);
			countryAccess.Setup(p => p.OwnersWithAccess(It.IsAny<ClaimsPrincipal>())).Returns(new List<string>() { "ES", "IDF", "FR", "DE" });
			var bController = new Mock<CampaignsController>(
                campaignService.Object,
                campaignCosmosService.Object,
				countryAccess.Object
			);
            bController.Setup(x => x.BuildCountryCountryCodes(It.IsAny<string>())).Returns("ES, IDF, FR, DE");
            bController.Setup(x => x.AddPaginateHeader(It.IsAny<Omega.Business.PagedResult<Campaign>>()));
            bController.Setup(x => x.AddPaginateHeader(It.IsAny<Omega.Business.PagedResult<CampaignEvolution>>()));

            bController.CallBase = true;
            return bController;
        }

        private void SetupListCampaignsInCampaignService(Omega.Business.PagedResult<CampaignEvolution> returnObject)
        {
            campaignService
                .Setup(x => x.GetCampaignsEvolution(It.IsAny<string>(), It.IsAny<int>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<string>(),
                    It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(),
                    It.IsAny<string>(), It.IsAny<bool?>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>(), It.IsAny<string>(),
                    It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<bool?>(), It.IsAny<StockOperator?>(), It.IsAny<StockOperator?>(), It.IsAny<string>(), It.IsAny<string>()))
                .ReturnsAsync(returnObject);
        }

        private Task<IActionResult> CallListCampaignsInController(string countryCode)
        {
            return campaignsController.Object.ListCampaigns(countryCode,
                    It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(),
                    It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool?>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<int?>(), It.IsAny<int?>(), It.IsAny<string>(), It.IsAny<bool?>(), It.IsAny<int>(), It.IsAny<int>(), It.IsAny<bool?>(), It.IsAny<StockOperator?>(), It.IsAny<StockOperator?>(), It.IsAny<string>());
        }
    }
}



Y quiero probar este endpoint:

        [HttpGet("Owners/{countryCode}/RetryOperations")]
        [Produces("application/json")]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        [ProducesResponseType(StatusCodes.Status204NoContent)]
        [Authorize(Policy = "Console")]
        public async Task<IActionResult> RetryOperations(
            [FromRoute][Required] string countryCode = "",
            [FromQuery] string campaignStatus = null,
            [FromQuery] int? pageSize = null,
            [FromQuery] int? page = null
            )
        {
            if (!countryAccess.WithAccess(countryCode, this.User))
            {
                return NoContent();
            }

            var campaigns = await _campaignService.GetCampaignsErrored(new CampaignsErroredQueryCommand(pageSize ?? 10, page ?? 1, countryCode, campaignStatus));

            if (campaigns.Results?.Count > 0)
            {
                AddPaginateHeader(campaigns);

                return Ok(campaigns.Results);
            }
            else
            {
                return NoContent();
            }
        }

Lo que quiero comprobar es que, como ya vimos antes, si se le pasa como valor a campaignStatus "CancelError", "PublishingError" o "SoldWithError" debería devolver un Ok o NoContent, y en caso contrario debería saltar el CommandValidator