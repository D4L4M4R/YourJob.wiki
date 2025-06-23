De esta clase necesito cubrir con pruebas L0 los métodos GetMarketplacesList, UpdateSoldWithError y FillFromCampaignGroupMarketplaces:

using Ald.Omega.Dispatcher.Application.Bases;
using Ald.Omega.Dispatcher.Application.Validations;
using Ald.Omega.Dispatcher.Domain;
using Infrastructure;
using Infrastructure.Exceptions;
using Omega.Business.Extensions;
using Omega.Business.Base.Enums;
using Omega.Business.Models.Campaign.Creation;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Runtime.CompilerServices;
using System.Threading.Tasks;
using static Infrastructure.InfrastructureConstants;
using Newtonsoft.Json;
using CosmosDBServices.CampaignServices;
using Ald.Omega.Dispatcher.Application.Campaigns;
using FluentValidation;

[assembly: InternalsVisibleTo("Plasma2API.Services.Test")]
namespace Ald.Omega.Dispatcher.Application.Services
{
    /// <summary>
    /// Business operations for campaigns
    /// </summary>    
    public class CampaignMarketplacesService : CampaignServiceBase, ICampaignMarketplacesService
    {
        /// <summary>
        /// SQL campaign repository
        /// </summary>
        private readonly ICampaignGroupCountryDelegationRepository _campaignGroupCountryDelegationRepository;

        /// <summary>
        /// SQL country delegation repository
        /// </summary>
        private readonly ICountryDelegationRepository _countryDelegationRepository;

        /// <summary>
        /// Campaign Validation Service
        /// </summary>
        private readonly ICampaignValidationService _campaignValidationService;
        /// <summary>
        /// CampaignCosmosDBServices
        /// </summary>
        private readonly ICampaignCosmosDBServices _campaignCosmosDBServices;
        /// <summary>
        /// CampaignCreateCommand fluent validator 
        /// </summary>
        private readonly IValidator<CampaignCreateCommand> _campaignValidator;

        /// <summary>
        /// Constructor
        /// </summary>
        /// <param name="campaignGroupCountryDelegationRepository"></param>
        /// <param name="countryDelegationRepository"></param>
        /// <param name="plasmaLogger"></param>        
        /// <param name="campaignRepository"></param>        
        public CampaignMarketplacesService(ICampaignGroupCountryDelegationRepository campaignGroupCountryDelegationRepository, ICountryDelegationRepository countryDelegationRepository, Ald.Omega.PlasmaLogger.Interfaces.IPlasmaLogger plasmaLogger, RepositorySQLServer.Repositories.ICampaignRepository campaignRepository, ICampaignValidationService campaignValidationService, ICampaignCosmosDBServices campaignCosmosDBServices, IValidator<CampaignCreateCommand> campaignValidator) : base(campaignRepository, plasmaLogger)
        {
            _campaignGroupCountryDelegationRepository = campaignGroupCountryDelegationRepository;
            _countryDelegationRepository = countryDelegationRepository;
            _campaignValidationService = campaignValidationService;
            _campaignCosmosDBServices = campaignCosmosDBServices;
            _campaignValidator = campaignValidator;
        }

        /// <summary>
        /// Validate if the campaign can be publish in the marketplace
        /// </summary>
        /// <param name="simplyCampaignSQL"></param>
        /// <param name="campaignModel"></param>
        /// <param name="marketplaceId"></param>
        /// <param name="owner"></param>
        /// <returns></returns>
        public async Task<(ValidationResultObject, int?)> ValidatePostMarketplace(SimplyCampaignSQL simplyCampaignSQL, CampaignModelCreationDTO campaignModel, string marketplaceId, string owner)
        {
            ValidationResultObject validationResultObject = new ValidationResultObject();
            CountryDelegationSecurityData countryDelegation;
            bool marketplaceExists;
            var campaignIdLog = campaignModel.CountrySource + " " + campaignModel.CampaignId;
            int? countryDelegationId;
            var finalOwner = owner != cInternationalCountry ? owner : simplyCampaignSQL.OwnerCountryCode;
            if (string.IsNullOrWhiteSpace(finalOwner))
            {
                throw new ArgumentException("Country empty", nameof(simplyCampaignSQL.OwnerCountryCode));
            }
            var validationError = CheckCampaignStatus(simplyCampaignSQL);
            if (!string.IsNullOrWhiteSpace(validationError))
            {
                throw new CampaignStatusException(validationError, simplyCampaignSQL.CampaignCountryId, marketplaceId,Infraestructure.Enums.OperationType.AddMarketPlace);
            }
            try
            {
                countryDelegation = _countryDelegationRepository.GetCountryDelegationByMarketplaceId(marketplaceId, finalOwner, true);
                countryDelegationId = countryDelegation?.Id;
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(simplyCampaignSQL.Id.ToString(), LogCodes.Error, "", $"Error getting country delegation: {ex.Message}", CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            if (countryDelegation == null)
            {
                validationResultObject.Result = false;
                validationResultObject.ErrorDescription.AddItem("MarketplaceId", "The marketplace doesn't exist or the country cannot publish on it");
                return (validationResultObject, countryDelegationId);
            }

            bool isAmzMock = countryDelegation.MarketplaceType == MarketplaceTypeEnum.Amz.Code;


            var current = simplyCampaignSQL.SimplyCampaignGroupCountryDelegations.SingleOrDefault(x => x.CountryDelegationId == countryDelegation.Id);
            marketplaceExists = false;
            if (current != null)
            {
                marketplaceExists = !current.AllowPostMarketplace;
            }


            if (marketplaceExists)
            {
                validationResultObject.Result = false;
                validationResultObject.ErrorDescription.Add("MarketplaceId", new List<string>() { $"The campaign already exists for this marketplace and its status is not '{CampaignMarketplaceStatus.Cancelled}' or '{CampaignMarketplaceStatus.PublishingError}'." });
                return (validationResultObject, countryDelegationId);
            }
            //PlateNumberValidation
            var existingOmegaId = CheckPlateNumber(new List<string>() { marketplaceId }, simplyCampaignSQL.PlateNumber, finalOwner, campaignModel.CountrySource);
            if (existingOmegaId != null)
            {
                throw (new PlateNumberConflictException($"PlateNumber already exists in the campaign with OmegaId: {existingOmegaId}", simplyCampaignSQL.PlateNumber, JsonConvert.SerializeObject(campaignModel), simplyCampaignSQL.CampaignCountryId,Infraestructure.Enums.OperationType.AddMarketPlace));
            }
            bool incompatibleMarketplaces = TestIncompatibleMk(isAmzMock, simplyCampaignSQL.SimplyCampaignGroupCountryDelegations.ToList());
            if (incompatibleMarketplaces)
            {
                validationResultObject.Result = false;
                validationResultObject.ErrorDescription.Add("MarketplaceId", new List<string>() { $"The new marketplace {marketplaceId} is incompatible with the existing ones" });
                return (validationResultObject, countryDelegationId);
            }

            try
            {
                campaignModel.MarketplaceId = marketplaceId;
                
                //Create CampaignCreateCommand to validate
                var campaignCreateCommand = FillCampaignCreateCommand(campaignModel, finalOwner);
                // Validate campaign create commands
                validationResultObject = ValidateCampaignCommands(campaignCreateCommand);
                if (!validationResultObject.Result) return (validationResultObject, countryDelegationId);
                //Valid values validation                
                await _campaignValidationService.ValidateValidValues(campaignCreateCommand, finalOwner, campaignIdLog, "", validationResultObject.ErrorDescription);

            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(simplyCampaignSQL.Id.ToString(), LogCodes.Error, "", $"Error validating values of the campaign for the new marketplace: {ex.Message}", CustomJsonConvert.SerializeObject(ex));
                throw;
            }

            if (validationResultObject.ErrorDescription?.Any() ?? false)
            {
                validationResultObject.Result = false;
                return (validationResultObject, countryDelegationId);
            }

            return (validationResultObject, countryDelegationId);
        }
        /// <summary>        
        /// Campaign custom fluent validations
        /// </summary>
        /// <param name="campaignCreateCommand"></param>                                       
        /// <returns></returns>
        public virtual ValidationResultObject ValidateCampaignCommands(CampaignCreateCommand campaignCreateCommand)
        {
            ValidationResultObject validationResult = new ValidationResultObject()
            {
                Result = true,
                ErrorDescription = new Dictionary<string, List<string>>()
            };

            var result = _campaignValidator.Validate(campaignCreateCommand);
            return ValidationResult(validationResult, result);
        }
        private static ValidationResultObject ValidationResult(ValidationResultObject validationResult, FluentValidation.Results.ValidationResult result)
        {
            if (result != null)
            {
                if (!result.IsValid)
                {
                    validationResult.Result = false;

                    foreach (var error in result.Errors)
                    {
                        validationResult.ErrorDescription.AddItem(error.ErrorCode, error.ErrorMessage);
                    }
                }
            }
            return validationResult;
        }
        /// <summary>
        /// Check if the campaign status is correct
        /// </summary>
        /// <param name="simplyCampaignSQL"></param>
        /// <returns></returns>
        private string CheckCampaignStatus(SimplyCampaignSQL simplyCampaignSQL)
        {
            if (simplyCampaignSQL == null)
                throw new ArgumentException(nameof(simplyCampaignSQL));

            if (simplyCampaignSQL.ValidationStatus != CampaignStatus.Created.ToString())
            {
                return $"The current status of the campaign '{simplyCampaignSQL.ValidationStatus}' is not valid. Only campaigns with status '{CampaignStatus.Created}' not 'SOLD' are allowed to be published in a new marketplace.";
            }
            if (simplyCampaignSQL.Sold)
            {
                return $"Only campaigns with status not 'SOLD' are allowed to be published in a new marketplace.";
            }
            return null;
        }
        /// <summary>
        /// Check if the campaign status is correct
        /// </summary>
        /// <param name="simplyCampaignSQL"></param>
        /// <returns></returns>
        private string CheckCampaignStatusDeletion(SimplyCampaignSQL simplyCampaignSQL)
        {
            if (simplyCampaignSQL == null)
                throw new ArgumentException(nameof(simplyCampaignSQL));

            if (simplyCampaignSQL.ValidationStatus != CampaignStatus.Created.ToString() && simplyCampaignSQL.ValidationStatus != CampaignStatus.Cancelled.ToString())
            {
                return $"The current status of the campaign '{simplyCampaignSQL.ValidationStatus}' is not valid.";
            }

            return null;
        }

        /// <summary>
        /// Return if the campaign exists in a marketplace incompatible with the current one
        /// If we are sending Mock / Amz -> all the existing ones should be "Mock / Amz"
        /// If we are sending Other  -> all the existing ones should be different from "Mock / Amz"
        /// </summary>
        /// <param name="isAmzMock"></param>
        /// <param name="lists"></param>
        /// <returns></returns>
        internal protected bool TestIncompatibleMk(bool isAmzMock, List<SimplyCampaignSQL.SimplyCampaignGroupCountryDelegation> lists)
        {
            if (isAmzMock)
            {
                //With amz and mock it should be unique!! If the existing ones are cancelled we can't allow it because the group could already exists and it wasn't included there because it was for other marketplace
                return lists?.Any() ?? false;
            }
            else
            {
                return lists?.Any(p => p.MarketplaceType == MarketplaceTypeEnum.Amz.Code) ?? false;
            }
        }

		/// <summary>
		/// Add the CampaignMarketplace to a campaign
		/// </summary>
		/// <param name="campaignId"></param>
		/// <param name="campaignGroupId"></param>
		/// <param name="campaignParentId"></param>
		/// <param name="countryDelegationId"></param>
		/// <param name="isDraft"></param>
		/// <returns></returns>
		public async Task<Dictionary<string, List<int>>> AddMarketplace(int campaignId, string omegaId, int campaignGroupId, int campaignParentId, int? countryDelegationId,bool isDraft)
        {
            if (!countryDelegationId.HasValue)
            {
                throw new ArgumentNullException(nameof(countryDelegationId));
            }
            (var mk, var operationIds) = await _campaignGroupCountryDelegationRepository.CreateWithRequest(campaignGroupId, countryDelegationId.Value, campaignParentId, campaignId, isDraft);
            if (!string.IsNullOrEmpty(mk)) 
                await _campaignCosmosDBServices.AddMarketplace(omegaId, mk);

            return operationIds;
        }

        /// <summary>
        /// Validate if the campaign can be publish in the marketplace
        /// </summary>
        /// <param name="simplyCampaignSQL"></param>
        /// <param name="owner"></param>
        /// <param name="marketplaceId"></param>
        /// <param name="countryDelegationId"></param>
        /// <returns></returns>
        public Task<ValidationResultObject> ValidateDeleteMarketplace(SimplyCampaignSQL simplyCampaignSQL, string owner, string marketplaceId, out int? countryDelegationId, bool isDraft)
        {
            ValidationResultObject validationResultObject = new ValidationResultObject();
            CountryDelegationSecurityData countryDelegation;
            SimplyCampaignSQL.SimplyCampaignGroupCountryDelegation campaignGroupCountryDelegation;
            var finalOwner = owner != cInternationalCountry ? owner : simplyCampaignSQL.OwnerCountryCode;
            if (string.IsNullOrWhiteSpace(finalOwner))
            {
                throw new ArgumentNullException(nameof(simplyCampaignSQL.OwnerCountryCode), $"Country source null");
            }
            var validationError = CheckCampaignStatusDeletion(simplyCampaignSQL);
            if (!string.IsNullOrWhiteSpace(validationError))
            {
                throw new CampaignStatusException(validationError, simplyCampaignSQL.CampaignCountryId, marketplaceId,Infraestructure.Enums.OperationType.RemoveMarketPlace);
            }
            try
            {
                countryDelegation = _countryDelegationRepository.GetCountryDelegationByMarketplaceId(marketplaceId, finalOwner, true);
                countryDelegationId = countryDelegation?.Id;
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(simplyCampaignSQL.Id.ToString(), LogCodes.Error, "", $"Error getting country delegation: {ex.Message}", CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            if (countryDelegation == null)
            {
                validationResultObject.Result = false;
                validationResultObject.ErrorDescription.Add("MarketplaceId", new List<string>() { "The marketplace doesn't exist or the country cannot publish on it." });
                return Task.FromResult(validationResultObject);
            }
            try
            {
                campaignGroupCountryDelegation = simplyCampaignSQL.SimplyCampaignGroupCountryDelegations.SingleOrDefault(x => x.CountryDelegationId == countryDelegation.Id);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(simplyCampaignSQL.Id.ToString(), LogCodes.Error, "", $"Error getting campaignGroupCountryDelegation: {ex.Message}", CustomJsonConvert.SerializeObject(ex));
                throw;
            }

            if (campaignGroupCountryDelegation == null)
            {
                validationResultObject.Result = false;
                validationResultObject.ErrorDescription.Add("MarketplaceId", new List<string>() { "The campaign doesn't exist for this marketplace." });
            }
            else if (!campaignGroupCountryDelegation.AllowCancelMarketplace && !isDraft)
            {
                validationResultObject.Result = false;
                validationResultObject.ErrorDescription.Add("Campaign", new List<string>() { "The current status of the campaign for this marketplace is not valid, should be Published or CancelError" });
            }

            return Task.FromResult(validationResultObject);
        }

		/// <summary>
		/// Cancel the CampaignMarketplace from a marketplace
		/// </summary>
		/// <param name="campaignId"></param>
		/// <param name="countryDelegationId"></param>        
		/// <param name="marketplaceId"></param>
		/// <param name="isDraft"></param>
		/// <returns></returns>
		public async Task<Dictionary<string, List<int>>> CancelMarketplace(int campaignId, string omegaId, int? countryDelegationId, string marketplaceId, bool isDraft)
        {
            if (!countryDelegationId.HasValue)
            {
                throw new ArgumentNullException(nameof(countryDelegationId));
            }

            try
            {
                if(isDraft)
                    await _campaignCosmosDBServices.DeleteMarketplace(omegaId, marketplaceId);
                var operationIds = await _campaignGroupCountryDelegationRepository.CancelWithRequest(campaignId, countryDelegationId.Value, isDraft);
                return operationIds;
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(campaignId.ToString(), LogCodes.Error, "", $"Error removing marketplace to campaign: {ex.Message}", CustomJsonConvert.SerializeObject(ex));
                throw;
            }
        }

        

        /// <summary>
        /// Return info of a campaign for a marketplace
        /// </summary>
        /// <param name="campaign"></param>
        /// <param name="marketplaceId"></param>
        /// <returns></returns>
        public async Task<CampaignMarketplace> GetMarketplace(SimplyCampaignSQL campaign, string marketplaceId)
        {
            try
            {
                return await _campaignGroupCountryDelegationRepository.GetCampaignMarketplace(campaign, marketplaceId);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(campaign.Id.ToString(), LogCodes.Error, "", $"Error getting CampaignMarketplace data: {ex.Message}", CustomJsonConvert.SerializeObject(ex));
                throw;
            }
        }

        /// <summary>
        /// Return a list of marketplaces where the campaign exists
        /// </summary>
        /// <param name="simplyCampaignSQL"></param>
        /// <returns></returns>
        public async Task<List<CampaignMarketplace>> GetMarketplacesList(SimplyCampaignSQL simplyCampaignSQL)
        {
            List<CampaignGroupCountryDelegationSQL> campaignGroupCountryDelegationSQL;
            List<CampaignMarketplace> campaignMarketplaces = new List<CampaignMarketplace>();

            try
            {
                campaignGroupCountryDelegationSQL = await _campaignGroupCountryDelegationRepository.GetListByCampaignGroupIdAsync(simplyCampaignSQL.CampaignGroupId);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(simplyCampaignSQL.Id.ToString(), LogCodes.Error, "", $"Error getting list of marketplaces: {ex.Message}", CustomJsonConvert.SerializeObject(ex));
                throw;
            }

            foreach (var campaignGroupCountryDelegation in campaignGroupCountryDelegationSQL)
            {
                campaignMarketplaces.Add(FillFromCampaignGroupMarketplaces(simplyCampaignSQL, campaignGroupCountryDelegation, campaignGroupCountryDelegation.CountryDelegation.MarketplaceDelegation.MarketplaceId));
            }

            return campaignMarketplaces;
        }

		/// <summary>
		/// Send a sold operation when the operation was wrong 
		/// </summary>
		/// <param name="campaign"></param>
		/// <param name="marketplaceId"></param>		
		public void UpdateSoldWithError(SimplyCampaignSQL campaign, string marketplaceId)
		{
			try
			{
				_campaignGroupCountryDelegationRepository.UpdateSoldWithErrorWithRequest(campaign, marketplaceId);
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(campaign.Id.ToString(), LogCodes.Error, "", $"Error updating SoldWithError: {ex.Message}", CustomJsonConvert.SerializeObject(ex));
				throw;
			}
		}

		/// <summary>
		/// FillFromCampaignGroupMarketplaces
		/// </summary>
		/// <param name="simplyCampaignSQL"></param>
		/// <param name="campaignGroupCountryDelegationSQL"></param>
		/// <param name="marketplaceId"></param>
		/// <returns></returns>
		internal protected virtual CampaignMarketplace FillFromCampaignGroupMarketplaces(SimplyCampaignSQL simplyCampaignSQL, CampaignGroupCountryDelegationSQL campaignGroupCountryDelegationSQL, string marketplaceId)
        {
            CampaignMarketplace campaignMarketplaceModel = null;

            if (campaignGroupCountryDelegationSQL != null)
            {
                campaignMarketplaceModel = new CampaignMarketplace()
                {
                    CampaignId = simplyCampaignSQL.OmegaId,
                    CancelDate = campaignGroupCountryDelegationSQL.CancelPublicationDate,
                    ErrorDetail = campaignGroupCountryDelegationSQL.PublicationErrorDetail,
                    MarketplaceId = marketplaceId,
                    PublicationDate = campaignGroupCountryDelegationSQL.PublicationDate,
                    Status = campaignGroupCountryDelegationSQL.PublicationStatus,
                    ExternalId = campaignGroupCountryDelegationSQL.ExternalId,
                    CorrectSendCustomizationFile = campaignGroupCountryDelegationSQL.CorrectSendCustomizationFile,
                    CustomizationPath = campaignGroupCountryDelegationSQL.CustomizationPath,
                    SoldWithError = campaignGroupCountryDelegationSQL.SoldWithError
                };
            }

            return campaignMarketplaceModel;
        }
    }
}


Esto es lo que ya hay, para que lo tomes de referencia:

using Ald.Omega.Dispatcher.Application.Campaigns;
using Ald.Omega.Dispatcher.Application.Services;
using Ald.Omega.Dispatcher.Application.Validations;
using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.PlasmaLogger.Interfaces;
using AutoFixture;
using CosmosDBServices.CampaignServices;
using FluentAssertions;
using FluentValidation;
using Infrastructure;
using Infrastructure.Exceptions;
using Moq;
using Omega.Business.Models.Campaign.Creation;
using Plasma2API.Services.Test.Factories;
using Plasma2API.Services.Tests.Factories;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using System.Threading.Tasks;
using Xunit;
using static Ald.Omega.Dispatcher.Domain.SimplyCampaignSQL;
using static Infrastructure.InfrastructureConstants;

namespace Plasma2API.Services.Tests
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class CampaignMarketplacesServiceTest_L0
    {
        /// <summary>
        /// SQL campaign repository
        /// </summary>
        private readonly Mock<ICampaignGroupCountryDelegationRepository> _campaignGroupCountryDelegationRepository;

        /// <summary>
        /// SQL country delegation repository
        /// </summary>
        private readonly Mock<ICountryDelegationRepository> _countryDelegationRepository;

        /// <summary>
        /// Service for campaigns
        /// </summary>
		private readonly Mock<ICampaignService> _campaignService;

        /// <summary>
		/// _campaignRepository
		/// </summary>
		protected readonly Mock<RepositorySQLServer.Repositories.ICampaignRepository> _campaignRepository;
        /// <summary>
        /// _plasmaLogger
        /// </summary>
        protected readonly Mock<IPlasmaLogger> _plasmaLogger;
        /// <summary>
        /// _campaignValidationService
        /// </summary>
        protected readonly Mock<ICampaignValidationService> _campaignValidationService;
        protected readonly CampaignMarketplacesService _campaignMarketplacesService;
        protected readonly Mock<ICampaignCosmosDBServices> _campaignCosmosDBServices;
        private readonly Mock<IValidator<CampaignCreateCommand>> _campaignValidator;

        SimplyCampaignSQL campaign;
        private Fixture _fixture = null;

        public CampaignMarketplacesServiceTest_L0()
        {
            _campaignGroupCountryDelegationRepository = new Mock<ICampaignGroupCountryDelegationRepository>();
            _countryDelegationRepository = new Mock<ICountryDelegationRepository>();
            _campaignService = new Mock<ICampaignService>();
            _campaignRepository = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>();
            _plasmaLogger = new Mock<IPlasmaLogger>();
            _campaignValidationService = new Mock<ICampaignValidationService>();
            _campaignCosmosDBServices = new Mock<ICampaignCosmosDBServices>();
            _campaignValidator = new Mock<IValidator<CampaignCreateCommand>>();

            _campaignMarketplacesService = new CampaignMarketplacesService(_campaignGroupCountryDelegationRepository.Object, _countryDelegationRepository.Object, _plasmaLogger.Object, _campaignRepository.Object, _campaignValidationService.Object, _campaignCosmosDBServices.Object, _campaignValidator.Object);
            _fixture = new Fixture();
			_fixture.Inject<int>(1);
			_fixture.Inject<string>("-");
			_fixture.Inject<bool?>(null);
            var cAux = _fixture.Create<SimplyCampaignSQL>();
			campaign = cAux with { ValidationStatus = "Created", Id = 12, PlateNumber = "1234GNK", SimplyCampaignGroupCountryDelegations = new List<SimplyCampaignSQL.SimplyCampaignGroupCountryDelegation>() { } };
        }

        [Fact]
        public async Task ValidatePostMarketplace_WithGoodCAmpaignAmz_ShouldWork()
        {
            //ARRANGE
            string marketplaceId = "Amazon";
            string owner = "ES";
            int countryDelegationId = 1;
                        
            _campaignRepository.Setup(x => x.CheckExistingPlateNumber(It.IsAny<List<string>>(), owner, It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns((string)null);
            _countryDelegationRepository.Setup(x => x.GetCountryDelegationByMarketplaceId(marketplaceId, owner, true)).Returns(new CountryDelegationSecurityData()
            {
                Id = countryDelegationId,
            });            
            _campaignValidationService.Setup(p => p.ValidateValidValues(It.IsAny<CampaignCreateCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<Dictionary<string, List<string>>>())).Returns(Task.CompletedTask);
			this.campaign.SimplyCampaignGroupCountryDelegations = new List<SimplyCampaignGroupCountryDelegation>() { new SimplyCampaignGroupCountryDelegation() };
			this.campaign.SimplyCampaignGroupCountryDelegations.FirstOrDefault().CountryDelegationId = countryDelegationId;
            this.campaign.SimplyCampaignGroupCountryDelegations.FirstOrDefault().PublicationStatus = "PublishingError";
			//ACT
			var result = await _campaignMarketplacesService.ValidatePostMarketplace(campaign, CampaignCommandsFactory.FillCampaignModelCreation(pricingCampaignModels: CampaignCommandsFactory.GetPricingCampaignModels(), imageModelCreationDTOs: CampaignImagesFactory.GetValidImages(), otherImageModelCreationDTOs: CampaignImagesFactory.GetValidImageList()), marketplaceId, owner);

            //ARRANGE
            result.Item1.Should().BeOfType<ValidationResultObject>();
            result.Item2.Should().Be(countryDelegationId);
            result.Item1.Result.Should().BeTrue();
        }

        [Fact]
        public async Task ValidatePostMarketplace_WithGoodCAmpaignPartner_ShouldWork()
        {
            //ARRANGE
            string marketplaceId = "LDA";
            string owner = "LDA";
            int countryDelegationId = 1;

            _campaignRepository.Setup(x => x.CheckExistingPlateNumber(It.IsAny<List<string>>(), owner, It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns((string)null);
            _countryDelegationRepository.Setup(x => x.GetCountryDelegationByMarketplaceId(marketplaceId, owner, true)).Returns(new CountryDelegationSecurityData()
            {
                Id = countryDelegationId
            });
            _campaignValidationService.Setup(x => x.ValidateValidValues(It.IsAny<CampaignCreateCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<Dictionary<string, List<string>>>()));
			this.campaign.SimplyCampaignGroupCountryDelegations = new List<SimplyCampaignGroupCountryDelegation>() { new SimplyCampaignGroupCountryDelegation() };
			this.campaign.SimplyCampaignGroupCountryDelegations.FirstOrDefault().CountryDelegationId = countryDelegationId;
			this.campaign.SimplyCampaignGroupCountryDelegations.FirstOrDefault().PublicationStatus = "PublishingError";

			//ACT
			var result = await _campaignMarketplacesService.ValidatePostMarketplace(campaign, CampaignCommandsFactory.FillCampaignModelCreation(pricingCampaignModels: CampaignCommandsFactory.GetPricingCampaignModels(), imageModelCreationDTOs: CampaignImagesFactory.GetValidImages(), otherImageModelCreationDTOs: CampaignImagesFactory.GetValidImageList()), marketplaceId, owner);

            //ARRANGE
            result.Item1.Should().BeOfType<ValidationResultObject>();
            result.Item2.Should().Be(countryDelegationId);
            result.Item1.Result.Should().BeTrue();
        }

        [Fact]
        public async Task ValidatePostMarketplace_WithGoodCAmpaignPlateNumberExists_ShouldThrowException()
        {
            //ARRANGE
            string marketplaceId = "LDA";
            string owner = "LDA";
            int countryDelegationId = 1;
            _campaignRepository.Setup(x => x.CheckExistingPlateNumber(It.IsAny<List<string>>(), owner, It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns("1234GNK");
            _countryDelegationRepository.Setup(x => x.GetCountryDelegationByMarketplaceId(marketplaceId, owner, true)).Returns(new CountryDelegationSecurityData()
            {
                Id = countryDelegationId
            });
            _campaignValidationService.Setup(x => x.ValidateValidValues(It.IsAny<CampaignCreateCommand>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<Dictionary<string, List<string>>>()));
            //ACT
            Func<Task> act = async () => await _campaignMarketplacesService.ValidatePostMarketplace(campaign, new CampaignModelCreationDTO(), marketplaceId, owner);
            //ASSERT
            await act.Should().ThrowAsync<PlateNumberConflictException>();



            //ARRANGE
            _campaignRepository.Setup(x => x.CheckExistingPlateNumber(It.IsAny<List<string>>(), owner, It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns((string)null);
            _countryDelegationRepository.Setup(x => x.GetCountryDelegationByMarketplaceId(marketplaceId, owner, true)).Returns((CountryDelegationSecurityData)null);
            //ACT
            var result = await _campaignMarketplacesService.ValidatePostMarketplace(campaign, new CampaignModelCreationDTO(), marketplaceId, owner);
            //ASSERT
            result.Item1.Should().BeOfType<ValidationResultObject>();
            result.Item2.Should().Be(null);
            result.Item1.Result.Should().BeFalse();
        }

        [Fact]
        public async Task AddMarketplace_WithGoodDataPartner_ShouldWork()
        {
            //ARRANGE
            int campaignId = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationID = 2;
            _countryDelegationRepository.Setup(x => x.GetByIdWithCountry(countryDelegationID)).Returns(new CountryDelegationSQL(new OwnerSQL("ES", "es-ES", "ES", "ES", "ES"), MarketplaceDelegationFactory.NewALDFLEXMarketplaceDelegation()) { Id = countryDelegationID });
            _campaignGroupCountryDelegationRepository.Setup(x => x.CreateWithRequest(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<int>(), campaignId, It.IsAny<bool>()));
            _campaignCosmosDBServices.Setup(x => x.AddMarketplace(It.IsAny<string>(), It.IsAny<string>()));
            //ACT
            await _campaignMarketplacesService.AddMarketplace(campaignId, "", campaignGroupId, campaignParentId, countryDelegationID, false);

            //ASSERT

        }

        [Fact]
        public async Task AddMarketplace_WithGoodDataAmz_ShouldWork()
        {
            //ARRANGE
            int campaignId = 1;
            int campaignGroupId = 1;
            int campaignParentId = 1;
            int countryDelegationID = 2;
            _countryDelegationRepository.Setup(x => x.GetByIdWithCountry(countryDelegationID)).Returns(new CountryDelegationSQL(new OwnerSQL("ES", "es-ES", "ES", "ES", "ES"), MarketplaceDelegationFactory.NewALDFLEXMarketplaceDelegation()) { Id = countryDelegationID });
            _campaignGroupCountryDelegationRepository.Setup(x => x.CreateWithRequest(It.IsAny<int>(), It.IsAny<int>(), It.IsAny<int>(), campaignId, It.IsAny<bool>()));
            _campaignCosmosDBServices.Setup(x => x.AddMarketplace(It.IsAny<string>(), It.IsAny<string>()));
            //ACT
            await _campaignMarketplacesService.AddMarketplace(campaignId, "", campaignGroupId, campaignParentId, countryDelegationID, false);

            //ASSERT
        }

        [Fact]
        public async Task ValidateDeleteMarketplace_WithGoodData_ShouldWork()
        {
            //ARRANGE
            string marketplaceId = "LDA";
            string owner = "LDA";
            int? countryDelegationId = 0;

            _countryDelegationRepository.Setup(x => x.GetCountryDelegationByMarketplaceId(marketplaceId, owner, true)).Returns(new CountryDelegationSecurityData() { Id=1});

            var cAux = campaign with
            {
                SimplyCampaignGroupCountryDelegations = new List<SimplyCampaignSQL.SimplyCampaignGroupCountryDelegation>()
                {
                    new SimplyCampaignSQL.SimplyCampaignGroupCountryDelegation() { CountryDelegationId = 1, PublicationStatus = CampaignMarketplaceStatus.Published.ToString() }
                }
            };

            //ACT
            var result = await _campaignMarketplacesService.ValidateDeleteMarketplace(cAux, owner, marketplaceId, out countryDelegationId, false);

            //ASSERT
            result.Should().BeOfType<ValidationResultObject>();            
            result.Result.Should().BeTrue();
            countryDelegationId.Value.Should().Be(1);



			//ARRANGE
			cAux = campaign with
			{
				ValidationStatus = CampaignStatus.Cancelled.ToString(),
			    SimplyCampaignGroupCountryDelegations = new List<SimplyCampaignSQL.SimplyCampaignGroupCountryDelegation>() { new SimplyCampaignSQL.SimplyCampaignGroupCountryDelegation() { CountryDelegationId = 1, PublicationStatus = CampaignMarketplaceStatus.CancelError.ToString() } 
                }
		    };

            //ACT
            result = await _campaignMarketplacesService.ValidateDeleteMarketplace(cAux, owner, marketplaceId, out countryDelegationId, false);

            //ASSERT
            result.Should().BeOfType<ValidationResultObject>();
            result.Result.Should().BeTrue();
            countryDelegationId.Value.Should().Be(1);
        }

        [Fact]
        public async Task ValidateDeleteMarketplace_WithWrongData_ShouldReturnFalse()
        {
            //ARRANGE
            string marketplaceId = "LDA";
            string owner = "LDA";
            int? countryDelegationId = 0;

            _countryDelegationRepository.Setup(x => x.GetCountryDelegationByMarketplaceId(marketplaceId, owner, true)).Returns(new CountryDelegationSecurityData());

            //ACT
            var result = await _campaignMarketplacesService.ValidateDeleteMarketplace(campaign, owner, marketplaceId, out countryDelegationId, false);

            //ASSERT
            result.Should().BeOfType<ValidationResultObject>();
            result.Result.Should().BeFalse();
            countryDelegationId.Value.Should().Be(countryDelegationId);

            //ARRANGE
            var aux = campaign with
            {
                SimplyCampaignGroupCountryDelegations = new List<SimplyCampaignSQL.SimplyCampaignGroupCountryDelegation>() { new SimplyCampaignSQL.SimplyCampaignGroupCountryDelegation() { CountryDelegationId = 1, PublicationStatus = "PublishingError" } }
            };

            //ACT
            result = await _campaignMarketplacesService.ValidateDeleteMarketplace(aux, owner, marketplaceId, out countryDelegationId, false);

            //ASSERT
            result.Should().BeOfType<ValidationResultObject>();
            result.Result.Should().BeFalse();
            countryDelegationId.Value.Should().Be(countryDelegationId);
        }

        [Fact]
        public async Task CancelMarketplace_WithGoodData_ShouldWork()
        {
            //ARRANGE
            string marketplaceId = "LDA";
            int campaignId = 1;
            int? countryDelegationId = 1;
            _campaignGroupCountryDelegationRepository.Setup(x => x.CancelWithRequest(campaignId, countryDelegationId.Value,false));
            //ACT
            Func<Task> act = async () => await _campaignMarketplacesService.CancelMarketplace(campaignId, "", countryDelegationId, marketplaceId,false);
            //Assert
            await act.Should().NotThrowAsync<ArgumentException>();
            await act.Should().NotThrowAsync<Exception>();
            _campaignCosmosDBServices.Verify(x => x.DeleteMarketplace(It.IsAny<string>(), It.IsAny<string>()), Times.Never());
        }
        [Fact]
        public async Task CancelMarketplace_WithGoodDataIsDraft_ShouldCallDeleteMarketplace()
        {
            //ARRANGE
            string marketplaceId = "LDA";
            int campaignId = 1;
            int? countryDelegationId = 1;
            _campaignGroupCountryDelegationRepository.Setup(x => x.CancelWithRequest(campaignId, countryDelegationId.Value, false));
            //ACT
            Func<Task> act = async () => await _campaignMarketplacesService.CancelMarketplace(campaignId, "", countryDelegationId, marketplaceId, true);
            //Assert
            await act.Should().NotThrowAsync<Exception>();
            _campaignCosmosDBServices.Verify(x => x.DeleteMarketplace(It.IsAny<string>(), It.IsAny<string>()), Times.Once());
        }
        [Fact]
        public async Task CancelMarketplace_WithNullCountryDelegation_ShouldWork()
        {
            //ARRANGE
            string marketplaceId = "LDA";
            int campaignId = 1;
            int? countryDelegationId = 1;
            _campaignGroupCountryDelegationRepository.Setup(x => x.CancelWithRequest(campaignId, countryDelegationId.Value, false));
            //ACT
            Func<Task> act = async () => await _campaignMarketplacesService.CancelMarketplace(campaignId, "", null, marketplaceId, false);
            //Assert
            await act.Should().ThrowAsync<ArgumentException>();
        }
        [Fact]
        public async Task CancelMarketplace_WithExceptionInRepository_ShouldWork()
        {
            //ARRANGE
            string marketplaceId = "LDA";
            int campaignId = 1;
            int? countryDelegationId = 1;
            _campaignGroupCountryDelegationRepository.Setup(x => x.CancelWithRequest(campaignId, countryDelegationId.Value, false)).Throws<Exception>();
            //ACT
            Func<Task> act = async () => await _campaignMarketplacesService.CancelMarketplace(campaignId, "", countryDelegationId, marketplaceId, false);
            //Assert
            await act.Should().ThrowAsync<Exception>();
        }        

        [Fact]
        public void TestIncompatibleMk_WithParameters_ShouldReturnBool()
        {
            //Arrange
            var campaignGroupCountryDelegation = new List<SimplyCampaignSQL.SimplyCampaignGroupCountryDelegation> { new SimplyCampaignSQL.SimplyCampaignGroupCountryDelegation { MarketplaceType = MarketplaceTypeEnum.Amz.Code } } ;
            //Act
            var result = _campaignMarketplacesService.TestIncompatibleMk(true, campaignGroupCountryDelegation);
            //Assert
            result.Should().BeTrue();

            //Arrange            
            //Act
            result = _campaignMarketplacesService.TestIncompatibleMk(false, campaignGroupCountryDelegation);
            //Assert
            result.Should().BeTrue();
        }

        [Fact]
        public async Task GetMarketplace_WithParameters_ShouldReturnCampaignMarketplace()
        {
			//Arrange
			var cAux = _fixture.Create<SimplyCampaignSQL>();
			campaign = cAux with { OwnerCountryCode = "ES" };
            _campaignGroupCountryDelegationRepository.Setup(x => x.GetCampaignMarketplace(It.IsAny<SimplyCampaignSQL>(), It.IsAny<string>())).ReturnsAsync(new CampaignMarketplace());                        
            //Act
            var result = await _campaignMarketplacesService.GetMarketplace(campaign, "3");
            //Assert
            result.Should().BeOfType(typeof(CampaignMarketplace));

			//Arrange
            _campaignGroupCountryDelegationRepository.Setup(x => x.GetCampaignMarketplace(It.IsAny<SimplyCampaignSQL>(), It.IsAny<string>())).ReturnsAsync((CampaignMarketplace)null);
            //Act            
            result = await _campaignMarketplacesService.GetMarketplace(campaign, "3");            
            //Assert
            result.Should().BeNull();
        }
        [Fact]
        public async Task GetMarketplace_WithNullCountryCode_ShouldThrowArgumentNullException()
        {
			//Arrange
			var cAux = _fixture.Create<SimplyCampaignSQL>();
			campaign = cAux with { OwnerCountryCode = null };
			_campaignGroupCountryDelegationRepository.Setup(x => x.GetCampaignMarketplace(It.IsAny<SimplyCampaignSQL>(), It.IsAny<string>())).Throws<Exception>();            
            //Act
            Func<Task> act = async () => await _campaignMarketplacesService.GetMarketplace(campaign, "3");
            //Assert
            await act.Should().ThrowAsync<Exception>();
        }
        [Fact]
        public async Task GetMarketplace_WithExceptionsThrowed_ShouldThrowException()
        {
			//Arrange
			var cAux = _fixture.Create<SimplyCampaignSQL>();
			var campaign = cAux with { OwnerCountryCode = "ES" };
			_campaignGroupCountryDelegationRepository.Setup(x => x.GetCampaignMarketplace(It.IsAny<SimplyCampaignSQL>(), It.IsAny<string>())).Throws<Exception>();
            var campaignMkService = new Mock<CampaignMarketplacesService>(_campaignGroupCountryDelegationRepository.Object, _countryDelegationRepository.Object, _plasmaLogger.Object, _campaignService.Object, _campaignRepository.Object);           
          
            //Act
            Func<Task> act = async () => await campaignMkService.Object.GetMarketplace(campaign, "3");
            //Assert
            await act.Should().ThrowAsync<Exception>();

			//Arrange
			campaign = cAux with { OwnerCountryCode = "ES" };
			_countryDelegationRepository.Setup(x => x.GetCountryDelegationByMarketplaceId(It.IsAny<string>(), It.IsAny<string>(), It.IsAny<bool>())).Returns(new CountryDelegationSecurityData());
            campaignMkService = new Mock<CampaignMarketplacesService>(_campaignGroupCountryDelegationRepository.Object, _countryDelegationRepository.Object, _plasmaLogger.Object, _campaignService.Object, _campaignRepository.Object);            
            _campaignGroupCountryDelegationRepository.Setup(x => x.Get(It.IsAny<int>(), It.IsAny<int>())).Throws<Exception>();
            //Act
            act = async () => await campaignMkService.Object.GetMarketplace(campaign, "3");
            //Assert
            await act.Should().ThrowAsync<Exception>();
        }
    }
}
