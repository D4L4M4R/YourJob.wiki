Ahora tengo que cubrir esta clase:

using Ald.Omega.Dispatcher.Application.Interfaces;
using Ald.Omega.Dispatcher.Application.Reservations;
using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Interfaces;
using Omega.Business.Extensions;
using Ald.Omega.Dispatcher.ServiceBus.Abstractions;
using Omega.Business.Base.Enums;
using AutoMapper;
using Azure.Storage.Queues;
using FluentValidation;
using Infrastructure;
using Infrastructure.Exceptions;
using RepositorySQLServer.Queries;
using RepositorySQLServer.Repositories;
using System;
using System.Collections.Generic;
using System.Text.Json;
using System.Threading.Tasks;
using Newtonsoft.Json;
using JsonSerializer = System.Text.Json.JsonSerializer;

namespace Ald.Omega.Dispatcher.Application.Services
{
    /// <summary>
    /// Batch service
    /// </summary>
    public class ReservationService : IReservationService
    {
        /// <summary>
        /// Log service
        /// </summary>
        private readonly PlasmaLogger.Interfaces.IPlasmaLogger _plasmaLogger;

        /// <summary>
        /// Auutomapper
        /// </summary>
        private readonly IMapper _mapper;

        private readonly IReservationRepository _reservationRepository;
        private readonly ICampaignRepository _campaignRepository;
        private readonly IReservationQueries _reservationQueries;
        private readonly QueueClient _queue;
        private static readonly JsonSerializerOptions _jsonOptions = new JsonSerializerOptions(JsonSerializerDefaults.Web);
        private readonly IValidator<CreateReservationCommand> _validator;
        private readonly IReservationNotificationManager _reservationNotificationManager;

        /// <summary>
        /// Constructor
        /// </summary>
        /// <param name="plasmaLogger"></param>
        /// <param name="mapper"></param>
        /// <param name="reservationRepository"></param>
        /// <param name="campaignRepository"></param>
        /// <param name="reservationQueries"></param>
        /// <param name="queue"></param>
        /// <param name="validator"></param>
        public ReservationService(PlasmaLogger.Interfaces.IPlasmaLogger plasmaLogger,
                            IMapper mapper,
                            IReservationRepository reservationRepository,
                            ICampaignRepository campaignRepository,
                            IReservationQueries reservationQueries,
                            QueueClient queue,
                            IValidator<CreateReservationCommand> validator,
                            IReservationNotificationManager reservationNotificationManager)
        {
            _plasmaLogger = plasmaLogger ?? throw new ArgumentNullException(nameof(plasmaLogger));
            _mapper = mapper ?? throw new ArgumentNullException(nameof(mapper));
            _reservationRepository = reservationRepository ?? throw new ArgumentNullException(nameof(reservationRepository));
            _campaignRepository = campaignRepository;
            _reservationQueries = reservationQueries;
            _queue = queue ?? throw new ArgumentNullException(nameof(queue));
            _validator = validator ?? throw new ArgumentNullException(nameof(validator));
            _reservationNotificationManager = reservationNotificationManager ?? throw new ArgumentNullException(nameof(reservationNotificationManager));
        }        

        /// <summary>
        /// Check: 
        /// - if quantity <= 0 -> Result false
        /// - If until utc date less than today or greater than new 7 days -> Result false
        /// </summary>
        /// <param name="command"></param>
        /// <returns></returns>
        public Dictionary<string, List<string>> ValidateAllowPost(CreateReservationCommand command)
        {            
            var validationErrorDescription = new Dictionary<string, List<string>>();

            try
            { 
                var result = _validator.Validate(command);
                if (!result.IsValid)
                {
                    foreach (var error in result.Errors)
                    {
                        validationErrorDescription.AddItem(error.ErrorCode, error.ErrorMessage);
                    }
                }
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, errorDescription: $"Error in ValidateAllowPut: " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            return validationErrorDescription;
        }
        /// <summary>
        /// Create new reservation
        /// </summary>
        /// <param name="command"></param>
        /// <param name="ownerCountryCode"></param>
        /// <param name="countryCountryCode">The tenant of the reservation message is with ownercode_countrycode</param>
        /// <returns></returns>
        public async Task<(int, Dictionary<string, List<int>>)> CreateReservationFromCampaignIdAsync(CreateReservationCommand command, string ownerCountryCode, string countryCountryCode)
        {
            // validation
            if (command == null)
            {
                throw new ArgumentNullException(nameof(command));
            }
            
            return await AddReservationAsync(command, ownerCountryCode, countryCountryCode).ConfigureAwait(false);
        }

        /// <summary>
        /// Add new reservation to DB
        /// </summary>        
        /// <param name="reservation"></param>
        /// <param name="ownerCountryCode"></param>
        /// <param name="countryCountryCode">The tenant of the reservation message is with ownercode_countrycode</param>
        /// <returns></returns>
        internal protected async Task<(int, Dictionary<string, List<int>>)> AddReservationAsync(CreateReservationCommand reservation, string ownerCountryCode, string countryCountryCode)
        {
            Dictionary<string, List<int>> operationIds;
            Reservation reservationCreated = null;
            ReservationData reservationData;
            try
            {
                reservationData = new ReservationData(reservation.CampaignId, reservation.Quantity, reservation.UntilUtc, reservation.ClientId);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Generic : Error creating reservationSQL " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }

            try
            {
                (reservationCreated, operationIds) = _reservationRepository.AddReservation(reservationData);
            }
            catch (Exception ex) when (ex is InitialStockException ||
                              ex is OutOfStockException)
            {
                _plasmaLogger.WriteLog(reservation?.CampaignId.ToString(), LogCodes.Warning, JsonConvert.SerializeObject(reservationData), $"Order Managing stock: Campaign:{reservation.CampaignId} - Client: {reservation.ClientId}.", CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            catch (InvalidOperationException)
            {
                throw;
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Generic error creating reservationSQL " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }

            var response = await _reservationNotificationManager.SendMessageToServiceBus(Actions.MessageTypes.ReservationCreated, reservationCreated.Id, reservationCreated.Campaign.OmegaId, reservationCreated.Campaign.CampaignCountryId, ownerCountryCode, countryCountryCode).ConfigureAwait(false);
            if(!response.result)
            {
                _plasmaLogger.WriteLog(reservationCreated.Campaign.CampaignCountryId, LogCodes.Warning, $"Message wasn't sent to the topic {response.message}. Campaign:{reservationCreated.Campaign.OmegaId} - Reservation:{reservationCreated.Id}");
            }
            try
            {
                var reservationCreatedEvent = new ReservationCreatedEvent(reservationCreated.Id.ToString(), reservationCreated.Campaign.OmegaId);
                // The message of the queue must be maximum 6 days 
                var delay = reservationCreated.UntilUtc - DateTime.UtcNow;

                if (delay > TimeSpan.FromDays(6))
                {
                    delay = TimeSpan.FromDays(6);
                }
                var result = await _queue.SendMessageAsync(
                    JsonSerializer.Serialize(reservationCreatedEvent, _jsonOptions), delay)
                    .ConfigureAwait(false);
            }
            catch (Exception ex)
            {
                // log critical as asynchronous processing will not be triggered
                _plasmaLogger.WriteLog(reservationCreated.ToString(), LogCodes.Error, "", $"Error sending new reservation event to queue: {ex.Message}", CustomJsonConvert.SerializeObject(ex));
            }

            return (reservationCreated.Id, operationIds);
        }

        /// <summary>
        /// Confirm reservation
        /// </summary>
        /// <param name="reservationId"></param>
        /// <param name="campaignId"></param>
        /// <returns></returns>
        public async Task ConfirmReservationAsync(int reservationId, SimplyCampaignSQL campaign)
        {
            Reservation reservation;
            try
            {
                reservation = _reservationRepository.ConfirmReservation(reservationId, campaign.Id);                
            }
            catch (ReservationNotFoundException)
            {
                throw;
            }
            catch (InvalidOperationException)
            {             
                throw;
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Generic error confirming reservation. " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            await _reservationNotificationManager.SendMessageToServiceBus(Actions.MessageTypes.ReservationConfirmed, reservationId, campaign.OmegaId, campaign.CampaignCountryId, campaign.OwnerSubscription, campaign.CountryCountryCode).ConfigureAwait(false);
        }

        /// <summary>
        /// Cancel reservation
        /// </summary>
        /// <param name="reservationId"></param>
        /// <param name="campaignId"></param>
        /// <returns></returns>
        public async Task<Dictionary<string, List<int>>> CancelReservationAsync(int reservationId, SimplyCampaignSQL campaign)
        {
            Reservation reservation;
            Dictionary<string, List<int>> operationIds;
            try
            {
                (reservation, operationIds) = _reservationRepository.CancelReservation(reservationId, campaign.Id);
            }
            catch (Exception ex) when (ex is InitialStockException ||
                              ex is OutOfStockException)
            {
                _plasmaLogger.WriteLog(reservationId.ToString(), LogCodes.Warning, string.Empty, $"Order Managing stock: {reservationId.ToString()}.", CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            catch (ReservationNotFoundException)
            {
                throw;
            }
            catch (InvalidOperationException)
            {             
                throw;
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(reservationId.ToString(), LogCodes.Error, receivedjson: string.Empty, errorDescription: $"Generic error cancelling reservation {reservationId} (campaign:{campaign.OmegaId}). " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            await _reservationNotificationManager.SendMessageToServiceBus(Actions.MessageTypes.ReservationCanceled, reservationId, campaign.OmegaId, campaign.CampaignCountryId, campaign.OwnerSubscription, campaign.CountryCountryCode).ConfigureAwait(false);
            return operationIds;
        }


        /// <summary>
        /// Get single reservation by internal id
        /// </summary>        
        /// <param name="reservationId"></param>
        /// <param name="campaignId"></param>
        /// <returns></returns>
        public async Task<Ald.Omega.Dispatcher.Domain.Views.ReservationModel> GetReservationAsync(int reservationId, int campaignId)
        {
            Ald.Omega.Dispatcher.Domain.Views.ReservationModel reservation;
            try
            {                
                reservation = await _reservationQueries.GetReservationById(campaignId, reservationId).ConfigureAwait(false);
            }
            catch (Exception ex)
            {
                
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Generic error getting single reservation. " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            return reservation;
        }

        /// <summary>
        /// Get reservations by campaign internal Id
        /// </summary>
        /// <param name="campaignId"></param>
        /// <returns></returns>
        public async Task<IEnumerable<Reservation>> GetReservationsByCampaignIdAsync(int campaignId)
        {
            IEnumerable<Reservation> reservations;
            try
            {
                 reservations = await _reservationRepository.GetReservationsByCampaignIdAsync(campaignId).ConfigureAwait(false);
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Generic error getting reservations. " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            return reservations;
        }
        /// <summary>
        /// Extends reservation
        /// </summary>
        /// <param name="campaignId"></param>
        /// <param name="reservationId"></param>
        /// <param name="untilUTCExtended"></param>        
        /// <exception cref = "ReservationNotFoundException"> Reservation not found </exception>
        /// <exception cref="System.InvalidOperationException">Reservation is not in active state.</exception>
        /// <exception cref="System.ArgumentException">UntilUtc must be after reservation date.</exception>
        public async Task ExtendsReservationAsync(int reservationId, DateTime untilUTCExtended, SimplyCampaignSQL campaign)
        {
            try
            {
                _reservationRepository.ExtendsReservation(campaign.Id, reservationId, untilUTCExtended);
            }
            catch (ReservationNotFoundException)
            {
                throw;
            }
            catch (InvalidOperationException)
            {
                throw;
            }
            catch (ArgumentException)
            {
                throw;
            }
            catch (Exception ex)
            {
                _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Generic error in ExtendsReservation. " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
                throw;
            }
            await _reservationNotificationManager.SendMessageToServiceBus(Actions.MessageTypes.ReservationExtended, reservationId, campaign.OmegaId, campaign.CampaignCountryId, campaign.OwnerSubscription, campaign.OwnerCountryCode).ConfigureAwait(false);
        }
    }
}


Y ya tengo preparado esto:

using Ald.Omega.Dispatcher.Application.Reservations;
using Ald.Omega.Dispatcher.Domain.Interfaces;
using Ald.Omega.PlasmaLogger.Interfaces;
using AutoMapper;
using Azure.Storage.Queues;
using FluentValidation;
using Moq;
using RepositorySQLServer.Queries;
using RepositorySQLServer.Repositories;
using System.Diagnostics.CodeAnalysis;
using System.Text.Json;
using Xunit;

namespace Plasma2API.Services.Test
{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class ReservationServiceTest_L0
    {
        private readonly Mock<IPlasmaLogger> _plasmaLogger;
        private readonly Mock<IMapper> _mapper;
        private readonly Mock<IReservationRepository> _reservationRepository;
        private readonly Mock<ICampaignRepository> _campaignRepository;
        private readonly Mock<IReservationQueries> _reservationQueries;
        private readonly Mock<QueueClient> _queue;
        private readonly Mock<JsonSerializerOptions> _jsonOptions;
        private readonly Mock<IValidator<CreateReservationCommand>> _validator;
        private readonly Mock<IReservationNotificationManager> _reservationNotificationManager;

        public ReservationServiceTest_L0()
        {
            _plasmaLogger = new Mock<IPlasmaLogger>();
            _mapper = new Mock<IMapper>();
            _reservationRepository = new Mock<IReservationRepository>();
            _campaignRepository = new Mock<ICampaignRepository>();
            _reservationQueries = new Mock<IReservationQueries>();
            _queue = new Mock<QueueClient>();
            _jsonOptions = new Mock<JsonSerializerOptions>(JsonSerializerDefaults.Web);
            _validator = new Mock<IValidator<CreateReservationCommand>>();
            _reservationNotificationManager = new Mock<IReservationNotificationManager>();
        }
    }
}
