Estoy haciendo tests L2 de este controlador:

using Ald.Omega.Dispatcher.Application.Campaigns.CampaignCommands;
using Ald.Omega.Dispatcher.Domain.Views;
using Ald.OmegaAdmin.Business.Model;
using FluentValidation;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Newtonsoft.Json;
using Omega.Business.Base.Enums;
using OmegaAdminAPI.Enums;
using OmegaAdminAPI.Interfaces;
using OmegaAdminAPI.Models;
using OmegaAdminAPI.Services;
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.Linq;
using System.Threading.Tasks;

namespace OmegaAdminAPI.Controllers
{
    [Route("")]
    [Authorize(Policy = "ALDUser")]
    public class CampaignsController : ControllerAccessBase, ICampaignSearcher
    {
        private readonly ICampaignService _campaignService;
        /// <summary>
        /// Campaign cosmos service
        /// </summary>
        protected readonly ICampaignCosmosDBServices _campaignCosmoServices;
        private readonly IValidator<CampaignNoteCreateCommand> _createNotesValidator;

        public CampaignsController(ICampaignService campaignService, ICampaignCosmosDBServices campaignCosmoServices, ICountryAccess countryAccess, IValidator<CampaignNoteCreateCommand> createNotesValidator) : base(countryAccess)
        {
            _campaignService = campaignService;
            _campaignCosmoServices = campaignCosmoServices;
            _createNotesValidator = createNotesValidator;
        }

        /// <summary>
        /// Return a page of campaigns for console home page
        /// </summary>
        /// <param name="countrySource"></param>
        /// <param name="pageSize"></param>
        /// <param name="page"></param>
        /// <param name="searchString"></param>
        /// <returns></returns>
        [HttpGet("/Campaigns/")]
        [Produces("application/json")]
        [ProducesResponseType(typeof(List<Campaign>), 200)]
        [ProducesResponseType(204)]
        [ProducesResponseType(500)]
        [Authorize(Policy = "Console")]
        public async Task<IActionResult> ListCampaignsForConsoleHome()
        {
            var campaigns = await _campaignService.GetCampaignsForConsoleHome();

            if (campaigns?.Count > 0)
            {
                return Ok(campaigns);
            }
            else
            {
                return NoContent();
            }
        }

        /// <summary>
        /// Return a page of campaigns filter by locale and a search string to Campaigns Evolution page
        /// </summary>
        /// <param name="countryCode"></param>
        /// <param name="ids"></param>
        /// <param name="description"></param>
        /// <param name="creationDateFrom"></param>
        /// <param name="creationDateTo"></param>
        /// <param name="marketplaceDelegationId"></param>
        /// <param name="campaignStatus"></param>
        /// <param name="marketplaceStatus"></param>
        /// <param name="category"></param>
        /// <param name="campaignSold"></param>
        /// <param name="brand"></param>
        /// <param name="model"></param>
        /// <param name="countryCountryCodes"></param>
        /// <param name="configuration"></param>
        /// <param name="engineType"></param>
        /// <param name="color"></param>
        /// <param name="interiorColor"></param>
        /// <param name="modificationDateFrom"></param>
        /// <param name="modificationDateTo"></param>
        /// <param name="pageSize"></param>
        /// <param name="page"></param>
        /// <param name="orderBy"></param>
        /// <param name="orderByDesc"></param>
        /// <param name="financeMode"></param>
        /// <returns></returns>
        [HttpGet("/Owners/{countryCode}/Campaigns/")]
        [Produces("application/json")]
        [ProducesResponseType(typeof(List<CampaignEvolution>), 200)]
        [ProducesResponseType(500)]
        [ProducesResponseType(204)]
        public async Task<IActionResult> ListCampaigns([FromRoute][Required] string countryCode = "", [FromQuery] string ids = null, [FromQuery] string description = null,
            [FromQuery] string creationDateFrom = null, [FromQuery] string creationDateTo = null, [FromQuery] string marketplaceDelegationId = null, [FromQuery] string campaignStatus = null, [FromQuery] string marketplaceStatus = null,
            [FromQuery] string category = null, [FromQuery] bool? campaignSold = null, [FromQuery] string brand = null, [FromQuery] string model = null, [FromQuery] string countryCountryCodes = null,
            [FromQuery] string configuration = null, [FromQuery] string engineType = null, [FromQuery] string color = null, [FromQuery] string interiorColor = null, [FromQuery] string modificationDateFrom = null, [FromQuery] string modificationDateTo = null,
            [FromQuery] int? pageSize = null, [FromQuery] int? page = null, [FromQuery] string orderBy = null, [FromQuery] bool? orderByDesc = false,
            [FromQuery] int? currentStock = null, [FromQuery] int? initialStock = null, [FromQuery] bool? initialStockLessThanCurrent = null, [FromQuery] StockOperator? currentStockOperator = null, [FromQuery] StockOperator? initialStockOperator = null,
            [FromQuery] string financeMode = null, [FromQuery] string soldWithErrors = null)
        {
            if (!string.IsNullOrEmpty(countryCode) && countryCode.Equals(SelectTextOptions.ALL.ToString(), StringComparison.OrdinalIgnoreCase))
            {
                countryCode = string.Empty;
            }
            if (!countryAccess.WithAccess(countryCode, this.User))
            {
                return NoContent();
            }

            countryCountryCodes = this.BuildCountryCountryCodes(countryCountryCodes);

            var campaigns = await _campaignService.GetCampaignsEvolution(countryCode, pageSize ?? 10, page ?? 1, ids, description, creationDateFrom, creationDateTo, marketplaceDelegationId, campaignStatus, marketplaceStatus, category, campaignSold, brand, model, orderBy, orderByDesc, countryCountryCodes,
                    configuration, engineType, color, interiorColor, modificationDateFrom, modificationDateTo, currentStock, initialStock, initialStockLessThanCurrent, currentStockOperator, initialStockOperator, financeMode, soldWithErrors);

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

        /// <summary>
        /// Return the detail of a campaign
        /// </summary>
        /// <param name="countryCode"></param>
        /// <param name="pageSize"></param>
        /// <param name="page"></param>
        /// <param name="searchString"></param>
        /// <returns></returns>
        [HttpGet("/Owners/{countryCode}/Campaigns/{id}")]
        [Produces("application/json")]
        [ProducesResponseType(typeof(Campaign), 200)]
        [ProducesResponseType(400)]
        [ProducesResponseType(500)]
        public async Task<IActionResult> GetCampaign([FromRoute][Required] string countryCode = "", [FromRoute][Required] string id = "", [FromQuery] bool? isOmegaId = false)
        {
            int sqlId = 0;
            var omegaId = string.Empty;

            if (!countryAccess.WithAccess(countryCode, this.User))
            {
                return NoContent();
            }

            if (isOmegaId ?? false)
            {
                omegaId = id;
            }
            else
            {
                if (!int.TryParse(id, out sqlId))
                {
                    return StatusCode(StatusCodes.Status400BadRequest);
                }
            }

            var campaign = await _campaignService.GetCampaignEvolutionDetail(sqlId, countryCode, omegaId);

            if (campaign == null)
                return StatusCode(StatusCodes.Status404NotFound);

            var campaignCarData = _campaignCosmoServices.GetCampaignCarData(campaign.OmegaId);
            if (campaignCarData != null)
            {
                campaign.Brand = campaignCarData.Brand;
                campaign.Model = campaignCarData.Model;
                campaign.Mileage = campaignCarData.Mileage;
                campaign.MileageUnitOfMeasure = campaignCarData.MileageUnitOfMeasure;
            }
            return Ok(campaign);
        }

        /// <summary>
		/// Update campaign status
		/// </summary>
		/// <param name="id"></param>		
		/// <param name="marketplaceDelegationDto"></param>		
		/// <returns></returns>
		[HttpPost("Campaigns/{id}/ChangeStatus")]
        [Produces("application/json")]
        [ProducesResponseType(400)]
        [ProducesResponseType(500)]
        [ProducesResponseType(204)]
        [Authorize(Policy = "Console")]
        public async Task<IActionResult> PatchStatus([FromRoute][Required] int? id, [FromBody] CampaignModificationBase campaignModification)
        {
            if (campaignModification.DataType.ToString() != CampaignModificationDataTypeEnum.CampaignStatus.ToString())
            {
                return BadRequest("DataType not valid");
            }
            await _campaignService.UpdateCampaignStatus(id ?? 0, campaignModification.Data, campaignModification.UserName);

            return NoContent();
        }

        /// <summary>
        /// Update campaign status
        /// </summary>
        /// <param name="campaignGroupId"></param>		
        /// <param name="marketplaceDelegationDto"></param>		
        /// <returns></returns>
        [HttpPost("Campaigns/{campaignGroupId}/ForceCloseOperation")]
        [Produces("application/json")]
        [ProducesResponseType(StatusCodes.Status404NotFound)]
        [ProducesResponseType(StatusCodes.Status409Conflict)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        [ProducesResponseType(StatusCodes.Status204NoContent)]
        [Authorize(Policy = "Console")]
        public async Task<IActionResult> ForceCloseOperation([FromRoute][Required] int? campaignGroupId)
        {
            var result = await _campaignService.UncheckCampingGroupSold(campaignGroupId ?? 0);

            if (result == null) return NotFound($"CampaignGroup with Id {campaignGroupId} Not Found");
            if (result == false) return Conflict($"CampaignGroup with Id {campaignGroupId} is not marked as sold");

            return NoContent();
        }


        [HttpGet("Owners/{countryCode}/RetryOperations")]
        [Produces("application/json")]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        [ProducesResponseType(StatusCodes.Status204NoContent)]
        [Authorize(Policy = "Console")]
        public async Task<IActionResult> RetryOperations(
            [FromRoute][Required] string countryCode = "",
            [FromQuery] string marketplaceId = null,
            [FromQuery] string campaignStatus = null,
            [FromQuery] int? pageSize = null,
            [FromQuery] int? page = null
            )
        {
            if (countryCode.Equals(SelectTextOptions.ALL.ToString(), StringComparison.OrdinalIgnoreCase))
            {
                countryCode = string.Empty;
            }
            if (!countryAccess.WithAccess(countryCode, this.User))
            {
                return NoContent();
            }

            var campaigns = await _campaignService.GetCampaignsErrored(new CampaignsErroredQueryCommand(pageSize ?? 10, page ?? 1, countryCode, marketplaceId, campaignStatus));

            if (campaigns?.Results?.Count > 0)
            {
                AddPaginateHeader(campaigns);

                return Ok(campaigns.Results);
            }
            else
            {
                return NoContent();
            }
        }

        [HttpPost("Owners/{countryCode}/RetryOperations")]
        [Produces("application/json")]
        [ProducesResponseType(typeof(List<CampaignErroredResultData>), 200)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        [ProducesResponseType(StatusCodes.Status204NoContent)]
        [Authorize(Policy = "Console")]
        public async Task<IActionResult> RetryOperations(
            [FromBody] List<CampaignErroredRequestData> erroredRequestRetry,
            [FromRoute][Required] string countryCode = "")
        {
            if (countryCode.Equals(SelectTextOptions.ALL.ToString(), StringComparison.OrdinalIgnoreCase))
            {
                countryCode = string.Empty;
            }
            if (!countryAccess.WithAccess(countryCode, this.User))
            {
                return NoContent();
            }

            var response = await _campaignService.RetryRequestsErrored(new CampaignsErroredSolvingCommand(erroredRequestRetry, countryCode));

            return Ok(response);
        }

        /// <summary>
        /// Return entity evolutions by locale and id
        /// </summary>
        /// <param name="countrySource"></param>
        /// <param name="id"></param>
        /// <returns></returns>
        [HttpGet("/Evolutions")]
        [Produces("application/json")]
        [ProducesResponseType(typeof(List<Evolution>), 200)]
        [ProducesResponseType(404)]
        [ProducesResponseType(500)]
        public async Task<IActionResult> GetDefaultEntityEvolutions([FromQuery][Required] int? entityType, [FromQuery][Required] int? id, [FromQuery] int? campaignGroupId, [FromQuery] int? elementsNumber = 0, [FromQuery] int? offset = 0)
        {
            var evolutions = await _campaignService.GetEntityEvolutionByCampaignsAndGroups(id ?? 0, entityType ?? 0, campaignGroupId, elementsNumber, offset);
            if (evolutions == null)
            {
                return NotFound($"{entityType} with Id {id} Not Found");
            }
            if (evolutions?.Results?.Any() ?? false)
            {
                AddPaginateHeader(evolutions);
                return Ok(evolutions.Results);
            }
            return NoContent();
        }


        [HttpGet("/Campaigns/{id}/Pricings/")]
        [Produces("application/json")]
        [ProducesResponseType(500)]
        [ProducesResponseType(typeof(List<PricingForGrid>), 200)]
        public async Task<IActionResult> GetGroupPricingsAsync([FromRoute][Required] int? id)
        {
            if (id.HasValue)
            {
                var pricings = await _campaignService.GetCampaignPricingsGridById(id.Value);

                if (pricings.Pricings.Any())
                {
                    return Ok(pricings);
                }
            }
            return NoContent();
        }

        #region Notes

        /// <summary>
        /// Gets the list of notes
        /// </summary>
        /// <param name="id"></param>
        /// <returns></returns>
        [HttpGet("/Campaigns/{id}/Notes")]
        [Produces("application/json")]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        [ProducesResponseType(StatusCodes.Status204NoContent)]
        [ProducesResponseType(typeof(List<CampaignNoteDTO>), StatusCodes.Status200OK)]
        public async Task<IActionResult> GetNotesAsync([FromRoute][Required] string id)
        {
            var isAdmin = countryAccess.IsAdmin(User);

            var notes = await _campaignService.GetCampaignNotes(id, GetUserName(), isAdmin);

            if (notes?.Count > 0)
            {
                return Ok(notes);
            }
            else
            {
                return NoContent();
            }
        }

        // <summary>
        /// Delete campaign note
        /// </summary>
        /// <param name="id"></param>			
        /// <param name="noteid"></param>			
        /// <returns></returns>
        [HttpGet("Campaigns/{id}/Notes/{noteid}")]
        [Produces("application/json")]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        [ProducesResponseType(StatusCodes.Status404NotFound)]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [Authorize(Policy = "Console")]
        public async Task<IActionResult> GetNote([FromRoute][Required] string id, [FromRoute][Required] int? noteId)
        {
            if (string.IsNullOrEmpty(id) || !noteId.HasValue)
                return BadRequest();

            var isAdmin = countryAccess.IsAdmin(User);

            var note = await _campaignService.GetCampaignNote(id, (int)noteId, GetUserName(), isAdmin);

            if (note is null)
            {
                return NotFound();
            }
            else
            {
                return Ok(note);
            }
        }

        /// <summary>
        /// Create campaign note
        /// </summary>
        /// <param name="id"></param>			
        /// <returns></returns>
        [HttpPost("Campaigns/{id}/Notes")]
        [Produces("application/json")]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        [ProducesResponseType(typeof(CampaignNoteDTO), StatusCodes.Status201Created)]
        [Authorize(Policy = "Console")]
        public async Task<IActionResult> AddNote([FromRoute][Required] string id, [FromBody] CampaignNoteCreationDTO campaignNoteCreation)
        {
            if (string.IsNullOrEmpty(id) || campaignNoteCreation is null)
                return BadRequest();

            var userName = GetUserName();

            var command = new CampaignNoteCreateCommand(campaignNoteCreation.IsPersonal, campaignNoteCreation.Content, id, userName);
            var errors = await _createNotesValidator.ValidateAsync(command);

            AddErrorsToModelState(errors);

            if (!ModelState.IsValid)
            {
                return BadRequest(ModelState);
            }

            var note = await _campaignService.AddCampaignNote(id, userName, campaignNoteCreation.Content, campaignNoteCreation.IsPersonal);

            return Created(note);
        }

        /// <summary>
        /// Create campaign note
        /// </summary>
        /// <param name="id"></param>			
        /// <returns></returns>
        [HttpPost("Campaigns/{id}/Notes/{noteid}")]
        [Produces("application/json")]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [Authorize(Policy = "Console")]
        public async Task<IActionResult> UpdateNote([FromRoute][Required] string id, [FromRoute][Required] int? noteId, [FromBody] CampaignNoteCreationDTO campaignNoteModification)
        {
            if (string.IsNullOrEmpty(id) || !noteId.HasValue || campaignNoteModification is null)
                return BadRequest();

            var userName = GetUserName();

            var command = new CampaignNoteCreateCommand(campaignNoteModification.IsPersonal, campaignNoteModification.Content, id, userName);
            var errors = await _createNotesValidator.ValidateAsync(command);

            AddErrorsToModelState(errors);

            if (!ModelState.IsValid)
            {
                return BadRequest(ModelState);
            }

            var isAdmin = countryAccess.IsAdmin(User);

            await _campaignService.UpdateCampaignNote(id, (int)noteId, campaignNoteModification.Content, campaignNoteModification.IsPersonal, userName, isAdmin);

            return NoContent();
        }

        /// <summary>
        /// Delete campaign note
        /// </summary>
        /// <param name="id"></param>			
        /// <param name="noteid"></param>			
        /// <returns></returns>
        [HttpDelete("Campaigns/{id}/Notes/{noteid}")]
        [Produces("application/json")]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        [ProducesResponseType(StatusCodes.Status204NoContent)]
        [Authorize(Policy = "Console")]
        public async Task<IActionResult> DeleteNote([FromRoute][Required] string id, [FromRoute][Required] int? noteId)
        {
            if (string.IsNullOrEmpty(id) || !noteId.HasValue)
                return BadRequest();

            var isAdmin = countryAccess.IsAdmin(User);

            await _campaignService.DeleteCampaignNote(id, (int)noteId, GetUserName(), isAdmin);

            return NoContent();
        }

        private string GetUserName()
        {
            return User?.Claims.Where(x => x.Type == "name").SingleOrDefault()?.Value ?? "";
        }

        #endregion
    }
}


Esta es la clase de test:


using Ald.OmegaAdmin.Business.Model;
using FluentAssertions;
using Microsoft.AspNetCore.TestHost;
using Microsoft.Extensions.DependencyInjection;
using Newtonsoft.Json;
using Omega.Business.Base.Enums;
using OmegaAdminAPI.Interfaces;
using OmegaAdminAPI.Models;
using OmegaAdminAPI.Services;
using OmegaAdminAPI.Tests.Base;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Threading.Tasks;
using Xunit;

namespace OmegaAdminAPI.Tests.Controllers
{
    [Trait("Level", "L2")]
    [ExcludeFromCodeCoverage]
    public class CampaignsControllerTest_L2 : ControllerBaseTests, IClassFixture<MockAuthorizationOmegaAdminAPIFactoryProgram<Program>>
    {
        public CampaignsControllerTest_L2(MockAuthorizationOmegaAdminAPIFactoryProgram<Program> factory) : base(factory)
        {
        }

        [Fact]
        public async Task CampaignsController_GetErroredRequests_ShoudReturnOkOrNoContent()
        {
            //arrange                        
            var path = "/Owners/ES/RetryOperations/";

            var client = _factory.WithWebHostBuilder(builder =>
            {
                builder.ConfigureTestServices(services =>
                {
                    services.AddScoped<ICampaignService, CampaignService>();
                    services.AddScoped<ICampaignCosmosDBServices, CampaignCosmosDBServices>();
                });
            })
            .CreateClient();

            var response = await DoCall(HttpMethod.Get, path, new List<HttpStatusCode>() { HttpStatusCode.OK, HttpStatusCode.NoContent }, client);

            var responseString = await response.Content.ReadAsStringAsync();
            var result = JsonConvert.DeserializeObject<List<CampaignEvolution>>(responseString);

            if (response.StatusCode == HttpStatusCode.OK)
            {
                result.Should().NotBeEmpty();
                result.Count.Should().BeGreaterThan(0);
            }
            else
                result.Should().BeEmpty();
        }

        [Fact]
        public async Task CampaignsController_withCorrectData_ShouldBeOk()
        {
            // 1. get Campaign
            //arrange                        
            var path = "/Owners/ES/Campaigns/";

            var client = _factory.WithWebHostBuilder(builder =>
            {
                builder.ConfigureTestServices(services =>
                {
                    services.AddScoped<ICampaignService, CampaignService>();
                    services.AddScoped<ICampaignCosmosDBServices, CampaignCosmosDBServices>();
                });
            })
            .CreateClient();

            var response = await DoCall(HttpMethod.Get, path, new List<HttpStatusCode>() { HttpStatusCode.OK }, client);

            //assert                        

            var responseString = await response.Content.ReadAsStringAsync();
            var result = JsonConvert.DeserializeObject<List<CampaignEvolution>>(responseString);

            result.Should().NotBeEmpty();
            response.StatusCode.Should().Be(HttpStatusCode.OK);
        }

        [Theory]
        [InlineData("leasing|loan|cash")]
        [InlineData("leasing|loan")]
        [InlineData("leasing|cash")]
        [InlineData("leasing")]
        [InlineData("cash")]
        [InlineData("cash|loan")]
        [InlineData("loan")]
        public async Task CampaignsController_WithFinanceMode_ShouldBeOk(string financeMode)
        {
            // 1. get Campaign
            //arrange                    
            var path = $"/Owners/ES/Campaigns?financeMode={financeMode}";
            //arrange
            var request = new HttpRequestMessage(HttpMethod.Get, path);
            var client = _factory.WithWebHostBuilder(builder =>
            {
                builder.ConfigureTestServices(services =>
                {
                    services.AddScoped<ICampaignService, CampaignService>();
                    services.AddScoped<ICampaignCosmosDBServices, CampaignCosmosDBServices>();
                });
            })
            .CreateClient();

            //act
            var response = await client.SendAsync(request);

            //assert   
            var responseString = await response.Content.ReadAsStringAsync();

            if (string.IsNullOrEmpty(responseString))
            {
                response.StatusCode.Should().Be(HttpStatusCode.NoContent);
            }
            else
            {
                var result = JsonConvert.DeserializeObject<List<CampaignEvolution>>(responseString);

                var listFMString = financeMode?.Split('|');
                var resultFinanceMode = result.FirstOrDefault().FinanceModes;
                if (listFMString.Length != 0)
                {
                    foreach (var item in listFMString)
                    {
                        Enum.TryParse<FinanceModes>(item, true, out FinanceModes output);
                        resultFinanceMode.Should().Contain(output);
                    }
                }
                else
                {
                    resultFinanceMode.Should().NotBeNull();
                }

                response.StatusCode.Should().Be(HttpStatusCode.OK);
            }
        }

        [Fact]
        public async Task AddUpdateDeleteAndGetNote_WithCorrectData_ShouldBeOk()
        {
            //-----------------
            // 1. get Campaign
            //-----------------

            // Arrange                        
            var path = "/Owners/ES/Campaigns/";

            var client = _factory.WithWebHostBuilder(builder =>
            {
                builder.ConfigureTestServices(services =>
                {
                    services.AddScoped<ICampaignService, CampaignService>();
                    services.AddScoped<ICampaignCosmosDBServices, CampaignCosmosDBServices>();
                });
            })
            .CreateClient();

            // Act
            var response = await DoCall(HttpMethod.Get, path, new List<HttpStatusCode>() { HttpStatusCode.OK }, client);

            // Assert
            var responseString = await response.Content.ReadAsStringAsync();
            var result = JsonConvert.DeserializeObject<List<CampaignEvolution>>(responseString);

            result.Should().NotBeEmpty();
            response.StatusCode.Should().Be(HttpStatusCode.OK);

            //Get the first campaign
            if (result.Count > 0)
            {
                //-------------------------------------------
                // 2. Create note associated to the campaign
                //-------------------------------------------

                // Arrange                        
                var campaign = result.First();

                path = $"/Campaigns/{campaign.OmegaId}/Notes/";

                var newNoteInfo = new CampaignNoteCreationDTO()
                {
                    Content = "My note content",
                    IsPersonal = true,
                };

                // Act
                response = await DoCall(HttpMethod.Post, path, new List<HttpStatusCode>() { HttpStatusCode.Created }, client, newNoteInfo);

                responseString = await response.Content.ReadAsStringAsync();
                var createdResultNote = JsonConvert.DeserializeObject<CampaignNoteDTO>(responseString);

                // Assert
                createdResultNote.Should().NotBeNull();
                createdResultNote.Content.Should().Be(newNoteInfo.Content);
                createdResultNote.IsPersonal.Should().Be(newNoteInfo.IsPersonal);

                //-----------------------------------
                // 3. Get the campaign list of notes
                //-----------------------------------

                // Arrange
                path = $"/Campaigns/{campaign.OmegaId}/Notes/";

                // Act 
                response = await DoCall(HttpMethod.Get, path, new List<HttpStatusCode>() { HttpStatusCode.OK }, client);
                responseString = await response.Content.ReadAsStringAsync();
                var listResultNotes = JsonConvert.DeserializeObject<List<CampaignNoteDTO>>(responseString);

                // Assert
                listResultNotes.Should().NotBeNull();
                listResultNotes.Should().HaveCount(1);
                listResultNotes[0].Content.Should().Be(newNoteInfo.Content);
                listResultNotes[0].IsPersonal.Should().Be(newNoteInfo.IsPersonal);

                //---------------------------------------------
                // 4. Get the campaign note just created by Id
                //---------------------------------------------

                // Arrange
                path = $"/Campaigns/{campaign.OmegaId}/Notes/{createdResultNote.Id}";

                // Act 
                response = await DoCall(HttpMethod.Get, path, new List<HttpStatusCode>() { HttpStatusCode.OK }, client);
                responseString = await response.Content.ReadAsStringAsync();
                var resultNote = JsonConvert.DeserializeObject<CampaignNoteDTO>(responseString);

                // Assert
                resultNote.Should().NotBeNull();
                resultNote.Content.Should().Be(newNoteInfo.Content);
                resultNote.IsPersonal.Should().Be(newNoteInfo.IsPersonal);

                //------------------------------------------
                // 5. Update the campaign note just created 
                //------------------------------------------

                // Arrange
                path = $"/Campaigns/{campaign.OmegaId}/Notes/{createdResultNote.Id}";

                var modifiedNoteInfo = new CampaignNoteCreationDTO()
                {
                    Content = "My modified note content",
                    IsPersonal = false,
                };

                // Act & Assert
                response = await DoCall(HttpMethod.Post, path, new List<HttpStatusCode>() { HttpStatusCode.NoContent }, client, modifiedNoteInfo);

                //-----------------------------------
                // 6. Get the campaign list of notes
                //-----------------------------------

                // Arrange
                path = $"/Campaigns/{campaign.OmegaId}/Notes/";

                // Act 
                response = await DoCall(HttpMethod.Get, path, new List<HttpStatusCode>() { HttpStatusCode.OK }, client);
                responseString = await response.Content.ReadAsStringAsync();
                listResultNotes = JsonConvert.DeserializeObject<List<CampaignNoteDTO>>(responseString);

                // Assert
                listResultNotes.Should().NotBeNull();
                listResultNotes.Should().HaveCount(1);
                listResultNotes[0].Content.Should().Be(modifiedNoteInfo.Content);
                listResultNotes[0].IsPersonal.Should().Be(modifiedNoteInfo.IsPersonal);

                //---------------------------------------------
                // 7. Get the campaign note just created by Id
                //---------------------------------------------

                // Arrange
                path = $"/Campaigns/{campaign.OmegaId}/Notes/{createdResultNote.Id}";

                // Act 
                response = await DoCall(HttpMethod.Get, path, new List<HttpStatusCode>() { HttpStatusCode.OK }, client);
                responseString = await response.Content.ReadAsStringAsync();
                resultNote = JsonConvert.DeserializeObject<CampaignNoteDTO>(responseString);

                // Assert
                resultNote.Should().NotBeNull();
                resultNote.Content.Should().Be(modifiedNoteInfo.Content);
                resultNote.IsPersonal.Should().Be(modifiedNoteInfo.IsPersonal);

                //------------------------------------------
                // 8. Delete the campaign note just created 
                //------------------------------------------

                // Arrange
                path = $"/Campaigns/{campaign.OmegaId}/Notes/{createdResultNote.Id}";

                // Act & Assert
                response = await DoCall(HttpMethod.Delete, path, new List<HttpStatusCode>() { HttpStatusCode.NoContent }, client);

                //-----------------------------------
                // 9. Get the campaign list of notes
                //-----------------------------------

                // Arrange
                path = $"/Campaigns/{campaign.OmegaId}/Notes/";

                // Act & Assert
                response = await DoCall(HttpMethod.Get, path, new List<HttpStatusCode>() { HttpStatusCode.NoContent }, client);
            }
        }
    }

}

Y funciona todo salvo una cosa:

Cuando estoy en modo test el método privado GetUserName() devuelve una cadena vacía y eso hace que el validador de AddNote devuelva que el userName es obligatorio