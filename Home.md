Si yo tengo esto:

using Ald.Omega.Dispatcher.Application.Interfaces;
using Ald.Omega.Dispatcher.Application.CampaignPricings;
using Ald.Omega.Dispatcher.Application.Validations;
using Ald.Omega.Dispatcher.Domain;
using AutoMapper;
using CosmosDBServices.CampaignServices;
using Infrastructure;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Omega.Business.Models.Campaign;
using RepositoryCosmosDB.Models;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using static Infrastructure.InfrastructureConstants;
using Ald.Omega.Dispatcher.Application.Campaigns;

namespace Plasma2API.Controllers
{
    /// <summary>
    /// Campaign sale prices controller
    /// </summary>    
    [Route("/Campaigns/{campaignId}/SalePrices")]
    [Authorize(Policy = "Country")]
    public abstract class SalePricesControllerBase : CampaignDependencyController
    {
        /// <summary>
        /// Current idType
        /// </summary>
        protected IdType IdType { get; set; }
        /// <summary>
        /// IsDraft
        /// </summary>
        protected bool IsDraft { get; set; }
        private readonly ICampaignPricingService _campaignPricingService;
        /// <summary>
        /// Default contructor
        /// </summary>
        /// <param name="plasmaLogger"></param>	
        /// <param name="campaignService"></param>	
        /// <param name="mapper"></param>
        /// <param name="campaignCosmosDBServices"></param>
        /// <param name="countryService"></param>
        /// <param name="campaignPricingService"></param>		
        protected SalePricesControllerBase(Ald.Omega.PlasmaLogger.Interfaces.IPlasmaLogger plasmaLogger,
                                    ICampaignService campaignService,
                                    IMapper mapper,
                                    ICampaignCosmosDBServices campaignCosmosDBServices,
                                    ICountryService countryService,
                                    ICampaignPricingService campaignPricingService) : base(campaignService, campaignCosmosDBServices, mapper, plasmaLogger, countryService)
        {
            _campaignPricingService = campaignPricingService;
        }
        /// <summary>
        /// Update pricings of a camapaign
        /// </summary>
        /// <param name="campaignId"></param>
        /// <param name="countrySource"></param>
        /// <returns></returns>
        [HttpDelete]
        internal protected async Task<IActionResult> DeleteAll(string campaignId, string countrySource = "")
        {
            var salePrices = new List<SalePriceModel>();
            return await PutDeleteAll(campaignId, salePrices, countrySource);
        }

        /// <summary>
        /// Delete one pricing from the pricings of the campaign
        /// </summary>
        /// <param name="campaignId"></param>
        /// <param name="pricingId"></param>
        /// <param name="countrySource"></param>
        /// <returns></returns>
        [Route("/Campaigns/{campaignId}/SalePrices/{pricingId}")]
        [HttpDelete]
        internal protected async Task<IActionResult> Delete(string campaignId, string pricingId, string countrySource)
        {
            var errorResult = new ObjectResult("Error updating sale prices")
            {
                StatusCode = StatusCodes.Status500InternalServerError
            };

            List<SalePrice> salePricesCosmos = null;

            if (string.IsNullOrWhiteSpace(pricingId) || !ModelState.IsValid)
            {
                return BadRequest(ModelState);
            }

            var resultCheckId = CheckIdSecondaryOperations(campaignId, IsDraft, IdType, out SimplyCampaignSQL campaignSQL, out SimplyCosmosCampaign campaign, out string countryClaim, countrySource);
            if (resultCheckId != null)
                return resultCheckId;

            var pricing = campaign.SalePrices.SingleOrDefault(x => x.PricingId == pricingId);
            if (pricing == null)
            {
                return NotFound();
            }

            campaign.SalePrices.Remove(pricing);

            // Check if pricings values are valid		
            salePricesCosmos = _mapper.Map<List<SalePrice>>(campaign.SalePrices);
            var validationsResult = DoValidations(salePricesCosmos, campaignSQL, campaign);
            if (validationsResult != null)
            {
                return validationsResult;
            }

            await _campaignPricingService.UpdateSalePrices(new UpdateSalePricesCommand(campaign, campaignSQL, salePricesCosmos));

            return NoContent();
        }

        /// <summary>
        /// Update sale prices of a camapaign
        /// </summary>
        /// <param name="campaignId"></param>
        /// <param name="salePrices"></param>
        /// <param name="countrySource"></param>
        /// <returns></returns>
        [HttpPut]
        internal protected async Task<IActionResult> Put(string campaignId, [FromBody] List<SalePriceModel> salePrices, string countrySource = "")
        {
            return await PutDeleteAll(campaignId, salePrices, countrySource);
        }

        /// <summary>
        /// Return a list of sale prices
        /// </summary>
        /// <param name="campaignId"></param>
        /// <param name="countrySource"></param>
        /// <returns></returns>
        [HttpGet]
        internal protected async Task<IActionResult> Get(string campaignId, string countrySource = "")
        {
            var errorResult = new ObjectResult("Error getting sale prices for that campaign")
            {
                StatusCode = StatusCodes.Status500InternalServerError
            };
            List<SalePriceModel> salePrices;

            var resultCheckId = CheckIdSecondaryOperations(campaignId, IsDraft, IdType, out SimplyCampaignSQL campaignSQL, out SimplyCosmosCampaign campaign, out string countryClaim, countrySource);
            if (resultCheckId != null)
                return await Task.Run(() => resultCheckId);
            salePrices = _mapper.Map<List<SalePriceModel>>(campaign.SalePrices);

            if (salePrices?.Any() ?? false)
            {

                return await Task.Run(() => StatusCode(StatusCodes.Status200OK, salePrices));
            }
            else
            {
                return await Task.Run(() => StatusCode(StatusCodes.Status204NoContent));
            }
        }

        /// <summary>
        /// Update the SalePrices of the campaign
        /// </summary>
        /// <param name="campaignId"></param>
        /// <param name="salePrices"></param>
        /// <param name="countrySource"></param>
        /// <returns></returns>
        internal protected virtual async Task<IActionResult> PutDeleteAll(string campaignId, List<SalePriceModel> salePrices, string countrySource)
        {
            var errorResult = new ObjectResult("Error updating sale prices")
            {
                StatusCode = StatusCodes.Status500InternalServerError
            };
            Dictionary<string, List<int>> operationIds = null;
            List<SalePrice> salePricesCosmos;
            UpdateResult updateResult;

            if (!ModelState.IsValid)
            {
                return BadRequest(ModelState);
            }

            var resultCheckId = CheckIdSecondaryOperations(campaignId, IsDraft, IdType, out SimplyCampaignSQL campaignSQL, out SimplyCosmosCampaign campaign, out string countryClaim, countrySource);
            if (resultCheckId != null)
                return resultCheckId;

            if (!campaignSQL.AllowChangeData && !IsDraft)
            {
                ModelState.AddModelError("Campaign", $"You can only modify the data of an unsold campaign with status '{CampaignStatus.Created}' and the status of the campaign in at least one marketplace is '{CampaignMarketplaceStatus.Published}' or '{CampaignMarketplaceStatus.Cancelled}'");
                return Conflict(ModelState);
            }

            // Check if pricings values are valid		
            salePricesCosmos = _mapper.Map<List<SalePrice>>(salePrices);
            var validationsResult = DoValidations(salePricesCosmos, campaignSQL, campaign);
            if (validationsResult != null)
            {
                return validationsResult;
            }

            // Update sale prices
            (updateResult, operationIds) = await _campaignPricingService.UpdateSalePrices(new UpdateSalePricesCommand(campaign, campaignSQL, salePricesCosmos, salePricesModel: salePrices));
            AddOperationIdsHeader(operationIds);
            switch (updateResult)
            {
                case UpdateResult.Ok:
                    return NoContent();
                case UpdateResult.ModificationNotMade:
                    return Ok("Sale prices not modified");
                default:
                    return errorResult;
            }
        }

        /// <summary>
        /// Do the validations of the pricings
        /// </summary>
        /// <param name="salePricesCosmos"></param>
        /// <param name="campaignSQL"></param>
        /// <param name="campaign"></param>
        /// <returns></returns>
        internal protected virtual IActionResult DoValidations(List<SalePrice> salePricesCosmos, SimplyCampaignSQL campaignSQL, SimplyCosmosCampaign campaign)
        {
            ValidationResultObject validationResult = null;
            validationResult = _campaignPricingService.ValidatePricings(campaignSQL.SimplyCampaignGroupCountryDelegations.ToList(), campaign.Pricings, salePricesCosmos, campaign.LoanPrices, campaign.MarketplaceId, campaign.SecondaryMarketplaces, campaign.ConditionType);

            if (!validationResult.Result)
            {
                AddErrorsToModelState(validationResult.ErrorDescription);
            }
            if (!ModelState.IsValid)
                return BadRequest(ModelState);

            //Check if target campaign allow pricings modifications
            validationResult = _campaignPricingService.ValidateAllowPutPricings(null, campaignSQL.ValidationStatus, campaignSQL.SimplyCampaignGroupCountryDelegations.ToList(), campaignSQL.Draft);
            if (!validationResult.Result)
            {
                AddErrorsToModelState(validationResult.ErrorDescription);
                return Conflict(ModelState);
            }

            return null;
        }

    }
}


Y tengo este controlador:

using Ald.Omega.Dispatcher.Application.Interfaces;
using Ald.Omega.Dispatcher.Application.CampaignPricings;
using AutoMapper;
using CosmosDBServices.CampaignServices;
using Infrastructure;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Omega.Business.Models.Campaign;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Threading.Tasks;
using Ald.Omega.Dispatcher.Application.Campaigns;

namespace Plasma2API.Controllers
{
    /// <summary>
    /// Campaign sale prices controller
    /// </summary>    
    [Route("/Campaigns/{campaignId}/SalePrices")]
    [Authorize(Policy = "Country")]
    [ExcludeFromCodeCoverage]
    public class SalePricesController : SalePricesControllerBase
    {
        /// <summary>
        /// Default contructor
        /// </summary>
        /// <param name="plasmaLogger"></param>	
        /// <param name="campaignService"></param>	
        /// <param name="mapper"></param>
        /// <param name="campaignCosmosDBServices"></param>
        /// <param name="countryService"></param>
        /// <param name="campaignPricingService"></param>		
        public SalePricesController(Ald.Omega.PlasmaLogger.Interfaces.IPlasmaLogger plasmaLogger,
                                    ICampaignService campaignService,
                                    IMapper mapper,
                                    ICampaignCosmosDBServices campaignCosmosDBServices,
                                    ICountryService countryService,
                                    ICampaignPricingService campaignPricingService) : base(plasmaLogger, campaignService, mapper, campaignCosmosDBServices, countryService, campaignPricingService)
        {
            IdType = IdType.OmegaId;
            IsDraft = false;
        }

        /// <summary>
        /// Update pricings of a camapaign
        /// </summary>
        /// <param name="campaignId"></param>
        /// <param name="countrySource"></param>
        /// <returns></returns>
        [HttpDelete]
        public async Task<IActionResult> DeleteAll(string campaignId, string countrySource = "")
        {
            return await base.DeleteAll(campaignId, countrySource);
        }

        /// <summary>
        /// Delete one pricing from the pricings of the campaign
        /// </summary>
        /// <param name="campaignId"></param>
        /// <param name="pricingId"></param>
        /// <param name="countrySource"></param>
        /// <returns></returns>
        [Route("/Campaigns/{campaignId}/SalePrices/{pricingId}")]
        [HttpDelete]
        public async Task<IActionResult> Delete(string campaignId, string pricingId, string countrySource)
        {
            return await base.Delete(campaignId, pricingId, countrySource);
        }

        /// <summary>
        /// Update sale prices of a camapaign
        /// </summary>
        /// <param name="campaignId"></param>
        /// <param name="salePrices"></param>
        /// <param name="countrySource"></param>
        /// <returns></returns>
        [HttpPut]
        public async Task<IActionResult> Put(string campaignId, [FromBody] List<SalePriceModel> salePrices, string countrySource = "")
        {
            return await base.Put(campaignId, salePrices, countrySource);
        }

        /// <summary>
        /// Return a list of sale prices
        /// </summary>
        /// <param name="campaignId"></param>
        /// <param name="countrySource"></param>
        /// <returns></returns>
        [HttpGet]
        public async Task<IActionResult> Get(string campaignId, string countrySource = "")
        {
            return await base.Get(campaignId, countrySource);
        }
    }
}

Haría falta que pusiera los métodos DeleteAll, Delete, Put y Get de SalePricesController?

Por otra parte también tengo este otro controlador:

using Ald.Omega.Dispatcher.Application.Interfaces;
using Ald.Omega.Dispatcher.Application.CampaignPricings;
using AutoMapper;
using CosmosDBServices.CampaignServices;
using Infrastructure;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Omega.Business.Models.Campaign;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Threading.Tasks;
using Ald.Omega.Dispatcher.Application.Campaigns;

namespace Plasma2API.Controllers.Campaigns
{
    /// <summary>
    /// Campaign sale prices controller
    /// </summary>    
    [Route("/Campaigns/drafts/cid/{campaignId}/SalePrices")]
    [Authorize(Policy = "Country")]
    [ExcludeFromCodeCoverage]
    public class SalePricesDraftController : SalePricesControllerBase
    {
        /// <summary>
        /// Default contructor
        /// </summary>
        /// <param name="plasmaLogger"></param>	
        /// <param name="campaignService"></param>	
        /// <param name="mapper"></param>
        /// <param name="campaignCosmosDBServices"></param>
        /// <param name="countryService"></param>
        /// <param name="campaignPricingService"></param>
        public SalePricesDraftController(Ald.Omega.PlasmaLogger.Interfaces.IPlasmaLogger plasmaLogger,
                                    ICampaignService campaignService,
                                    IMapper mapper,
                                    ICampaignCosmosDBServices campaignCosmosDBServices,
                                    ICountryService countryService,
                                    ICampaignPricingService campaignPricingService) : base(plasmaLogger, campaignService, mapper, campaignCosmosDBServices, countryService, campaignPricingService)
        {
            IdType = IdType.OmegaId;
            IsDraft = true;
        }

        /// <summary>
        /// Delete one pricing from the pricings of the campaign
        /// </summary>
        /// <param name="campaignId"></param>
        /// <param name="pricingId"></param>
        /// <param name="countrySource"></param>
        /// <returns></returns>
        [Route("/Campaigns/drafts/cid/{campaignId}/SalePrices/{pricingId}")]
        [HttpDelete]
        public new async Task<IActionResult> Delete(string campaignId, string pricingId, string countrySource)
        {
            return await base.Delete(campaignId, pricingId, countrySource);
        }
    }
}

que necesito que tenga los mismos endpoints que SalePricesController pero cuya ruta quiero que empiece por "/Campaigns/drafts/cid/"