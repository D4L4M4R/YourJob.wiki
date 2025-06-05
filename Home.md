Ahora de esta clase:

using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
using Omega.Business.Base.Enums;
using Ald.Omega.PlasmaLogger.Interfaces;
using CosmosDBServices.CampaignServices;
using Infrastructure;
using Newtonsoft.Json;
using RepositoryCosmosDB.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using static Ald.Omega.Dispatcher.ServiceBus.Abstractions.Actions;
using static Infrastructure.InfrastructureConstants;
using Ald.Omega.Dispatcher.ServiceBus.ServiceBusBase;
using Ald.Omega.Dispatcher.ServiceBus.Messages;
using Microsoft.Extensions.Options;

namespace MarketplaceCommunicator.Helpers
{

    /// <summary>
    /// Process the result for any process done with a campaign
    /// </summary>
    public class ProcessResultCampaign : IProcessResultCampaign
	{
		private readonly RepositorySQLServer.Repositories.ICampaignRepository _campaignRepository;		
		private readonly IPlasmaLogger _plasmaLogger;
		private readonly ICampaignCosmosDBServices _campaignCosmosServices;
        private readonly IServiceBusMessageRepository _serviceBusMessageRepository;        
		private readonly IBatchRepository _batchRepository;
		private readonly Ald.Omega.Dispatcher.ServiceBusServices.Interfaces.IServiceBusGeneric _serviceBusGeneric;
        private readonly IBatchServiceBusSender _batchServiceBusSender;
        private readonly IOptions<ServiceSettings> _serviceSettings;

        /// <summary>
        /// Cons
        /// </summary>
        /// <param name="campaignRepository"></param>
        /// <param name="plasmaLogger"></param>
        /// <param name="campaignCosmosServices"></param>
        /// <param name="serviceBusMessageRepository"></param>
        /// <param name="ownerRepository"></param>
        /// <param name="batchRepository"></param>
        /// <param name="serviceBusGeneric"></param>
        /// <param name="batchServiceBusSender"></param>
        /// <param name="serviceSettings"></param>
        public ProcessResultCampaign(RepositorySQLServer.Repositories.ICampaignRepository campaignRepository, IPlasmaLogger plasmaLogger, ICampaignCosmosDBServices campaignCosmosServices, IServiceBusMessageRepository serviceBusMessageRepository, IOwnerRepository ownerRepository, IBatchRepository batchRepository, Ald.Omega.Dispatcher.ServiceBusServices.Interfaces.IServiceBusGeneric serviceBusGeneric, IBatchServiceBusSender batchServiceBusSender,
			IOptions<ServiceSettings> serviceSettings)
		{
			_campaignRepository = campaignRepository;
			_plasmaLogger = plasmaLogger;
			_campaignCosmosServices = campaignCosmosServices;
            _serviceBusMessageRepository = serviceBusMessageRepository;            
			_batchRepository = batchRepository;
			_serviceBusGeneric = serviceBusGeneric;
			_batchServiceBusSender = batchServiceBusSender;
            _serviceSettings = serviceSettings;
        }

		/// <summary>
		/// Process the error when something fails into the process campaign result
		/// </summary>
		/// <param name="campaign"></param>
		/// <param name="campaignGroupFeed"></param>
		/// <param name="errorMessage"></param>
		/// <param name="serviceBusMessage"></param>
		/// <param name="action"></param>		
		/// <param name="countryDelegationId"></param>		
		/// <param name="fromImages">Process error campaign comes from the processing images</param>		
		/// <param name="notes"></param>	
		/// <param name="updateCampaignStatus"></param>
		/// <param name="batchId"></param>
		/// <returns></returns>
		public async Task ProcessErrorCampaign(Campaign campaign, CampaignGroupFeeds campaignGroupFeed, string errorMessage, bool serviceBusMessage, ActionEvolution action, int countryDelegationId, bool fromImages, string notes = "", bool updateCampaignStatus = false, int? batchId = null)
		{
			var campaignId = campaign.Id;
			string newStatusString;
			var campaignSQL = campaignGroupFeed.Campaigns.OrderByDescending(o => o.Id).First();
			var previousStatus = campaignSQL.ValidationStatus;
			var batchUpdate = new List<int>();
			List<int> operationsIdsClosed = null;
            var campaignGroupCountryDelegation = campaignGroupFeed.CampaignGroupCountryDelegation?.SingleOrDefault(x => x.CountryDelegationId == countryDelegationId);
			var marketplaceId = campaignGroupCountryDelegation.MarketplaceIdEnc;
			if (!fromImages)
			{
				var newStatus = CampaignMarketplaceStatus.PublishingError;
				newStatusString = newStatus.ToString();
				previousStatus = campaignGroupCountryDelegation.PublicationStatus;

				if (campaignGroupCountryDelegation != null)
				{
					campaignGroupCountryDelegation.PublicationStatus = newStatus.ToString();
					campaignGroupCountryDelegation.PublicationErrorDetail = errorMessage;
					campaignGroupCountryDelegation.SubmissionError = errorMessage;
				}
			}
			else
			{
				var newStatus = CampaignStatus.ImagesError;
				newStatusString = newStatus.ToString();
				campaign.CampaignStatus = newStatus.Code;
				campaign.CampaignStatusSQL = newStatus.Code;
				campaignSQL.SetValidationStatus(newStatus);
				campaignSQL.SetErrorDetail(errorMessage);
			}

			try
			{
				_campaignRepository.SaveCampaignProcessFeedErrorResult(campaignGroupFeed, campaignSQL, out batchUpdate, out operationsIdsClosed, countryDelegationId, notes: notes, action: action, statusFrom: previousStatus, statusTo: newStatusString, batchId: batchId);
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(campaignId, LogCodes.Error, errorDescription: $"Error updating campaign in SQL: {ex.Message}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
				throw;
			}

			try
			{
				await _campaignCosmosServices.UpdateCampaign(campaign, campaign.CountryDelegationId);
			}
			catch (Exception ex)
			{
				_plasmaLogger.WriteLog(campaignId, LogCodes.Error, errorDescription: $"Error updating campaign in Cosmos: {ex.Message}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
			}
			if (batchUpdate.Any())
			{
				var batchs = (_batchRepository.GetByListId(batchUpdate)).ToList();
				foreach (var batch in batchs)
				{
					await SendBatchBus(batch, errorMessage, countryDelegationId);
				}
			}

			if (serviceBusMessage)
			{
				await SendCampaignBus(campaignGroupFeed.Campaigns.First(), errorMessage, countryDelegationId, newStatusString, marketplaceId, operationsIdsClosed);
			}

			switch (action.Code)
			{
				case "ErrorProcessingImages":
				case "ErrorUpdateImages":
					_plasmaLogger.WriteLog(campaignId, LogCodes.ProcessImageKo, errorDescription: errorMessage);
					break;
				case "Feed":
					_plasmaLogger.WriteLog(campaignId, LogCodes.ProcessFeedCampaign, errorDescription: errorMessage);
					break;
				default:
					_plasmaLogger.WriteLog(campaignId, LogCodes.Error, errorDescription: errorMessage);
					break;
			}
		}

		/// <summary>
		/// Send message to bus for Batch
		/// </summary>
		/// <param name="batch"></param>
		/// <param name="error"></param>
		/// <param name="countryDelegationId"></param>
		/// <returns></returns>
		private async Task<bool> SendBatchBus(BatchSQL batch, string error, int countryDelegationId)
		{
			return await _batchServiceBusSender.SendBatchBus(batch, countryDelegationId);	
		}

        /// <summary>
        /// Sent the result of the process of campaign to the bus.
        /// </summary>
        /// <param name="campaignFeed"></param>
        /// <param name="error"></param>
        /// <param name="countryDelegationId"></param>
        /// <param name="status"></param>
        /// <param name="marketplaceId"></param>
        /// <param name="operationsIdsClosed"></param>
        /// <returns></returns>
        internal protected virtual async Task<bool> SendCampaignBus(CampaignGroupFeeds.CampaignFeed campaignFeed, string error, int countryDelegationId, string status, string marketplaceId = "", List<int> operationsIdsClosed = null)
		{
			CampaignMessage busCampaign = new CampaignMessage(CampaignActions.PublishCampaignMarketplace, campaignFeed.CampaignCountryId, campaignFeed.LaunchDate, status, campaignFeed.OmegaId, campaignFeed.GroupSKU, campaignFeed.ParentSKU, marketplaceId, operationsIdsClosed);

			Response response = null;
			bool busResult = false;

			busCampaign.ErrorDetail = error;

			try
			{
				if (_serviceSettings.Value.SendServiceBusMessage)
				{
					response = await _serviceBusGeneric.SendGenericMessageAsync(campaignFeed.OwnerSubscriptionFilter, busCampaign);
				}
				else
				{
					response = new Response() { result = true, messageBody = JsonConvert.SerializeObject(busCampaign), messageId = campaignFeed.OwnerSubscriptionFilter+"_"+Guid.NewGuid().ToString() };
				}
                busResult = response.result;
			}
			catch(Exception ex)
			{
				WriteLogHelper("Error sending bus message in feed Submission Result", LogCodes.Error, campaignFeed.OmegaId, CustomJsonConvert.SerializeObject(ex));
				busResult = false;
			}
			if (busResult)
			{
				try
				{
					var serviceBusMessageData = new ServiceBusMessageData(countryDelegationId,
						EntityTypeEnum.Campaign,
						busCampaign.OmegaId,
						response.messageId,
						response.messageBody,
						DateTime.Now.ToUniversalTime());
                    
                    await _serviceBusMessageRepository.AddNewServiceBusMessageDataAsync(serviceBusMessageData);
                }
				catch (Exception ex)
				{
					WriteLogHelper("Error saving bus message in feed Submission Result", LogCodes.Error, campaignFeed.OmegaId, CustomJsonConvert.SerializeObject(ex));
				}
			}
			else
			{
				WriteLogHelper($"Error sending campaign to bus service in feed Submission Result response message: {response?.message} ", LogCodes.Error, campaignFeed.OmegaId);
			}
			return busResult;
		}

		/// <summary>
		/// Helper to write to the log
		/// </summary>
		/// <param name="message"></param>
		/// <param name="logCodes"></param>
		/// <param name="campaginId"></param>
		/// <param name="exceptionMessage"></param>
		private void WriteLogHelper(string message, LogCodes logCodes, string campaginId, string exceptionMessage = "")
		{
			_plasmaLogger.WriteLog(campaginId, logCodes, "", errorDescription: message, exceptionMessage: exceptionMessage);
		}
	}
}

Tengo que cubrir los métodos ProcessErrorCampaign y SendCampaignBus.

Tengo esto preparado:

using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.PlasmaLogger.Interfaces;
using CosmosDBServices.CampaignServices;
using Infrastructure;
using MarketplaceCommunicator.Helpers;
using Microsoft.Extensions.Options;
using Moq;
using Omega.Business.Base.Enums;
using System.Diagnostics.CodeAnalysis;
using Xunit;

namespace MarketplaceCommunicator.Test.Helpers
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class ProcessResultCampaignTest_L0
    {
        private readonly Mock<RepositorySQLServer.Repositories.ICampaignRepository> _campaignRepository;
        private readonly Mock<IPlasmaLogger> _plasmaLogger;
        private readonly Mock<ICampaignCosmosDBServices> _campaignCosmosServices;
        private readonly Mock<IServiceBusMessageRepository> _serviceBusMessageRepository;
        private readonly Mock<IOwnerRepository> _ownerRepository;
        private readonly Mock<IBatchRepository> _batchRepository;
        private readonly Mock<Ald.Omega.Dispatcher.ServiceBusServices.Interfaces.IServiceBusGeneric> _serviceBusGeneric;
        private readonly Mock<IBatchServiceBusSender> _batchServiceBusSender;
        private readonly Mock<IOptions<ServiceSettings>> _serviceSettings;

        private readonly Mock<ProcessResultCampaign> _processResultCampaign;

        public ProcessResultCampaignTest_L0()
        {
            _campaignRepository = new Mock<RepositorySQLServer.Repositories.ICampaignRepository>(MockBehavior.Strict);
            _plasmaLogger = new Mock<IPlasmaLogger>(MockBehavior.Strict);
            _campaignCosmosServices = new Mock<ICampaignCosmosDBServices>(MockBehavior.Strict);
            _serviceBusMessageRepository = new Mock<IServiceBusMessageRepository>(MockBehavior.Strict);
            _ownerRepository = new Mock<IOwnerRepository>(MockBehavior.Strict);
            _batchRepository = new Mock<IBatchRepository>(MockBehavior.Strict);
            _serviceBusGeneric = new Mock<Ald.Omega.Dispatcher.ServiceBusServices.Interfaces.IServiceBusGeneric>(MockBehavior.Strict);
            _batchServiceBusSender = new Mock<IBatchServiceBusSender>(MockBehavior.Strict);
            _serviceSettings = new Mock<IOptions<ServiceSettings>>(MockBehavior.Strict);

            _processResultCampaign = new Mock<ProcessResultCampaign>(
                _campaignRepository.Object,
                _plasmaLogger.Object,
                _campaignCosmosServices.Object,
                _serviceBusMessageRepository.Object,
                _ownerRepository.Object,
                _batchRepository.Object,
                _serviceBusGeneric.Object,
                _batchServiceBusSender.Object,
                _serviceSettings.Object
            )
            {
                CallBase = true
            };
         
            _plasmaLogger.Setup(x => x.WriteLog(It.IsAny<string>(), It.IsAny<LogCodes>(), It.IsAny<string>(), It.IsAny<string>(), It.IsAny<string>())).Returns(true).Verifiable("Logger not executed");
        }
    }
}
