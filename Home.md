Ahora de esta clase, todos los métodos que tienen "WithContext" en el nombre. Acuérdate de que en los métodos de los test no tiene que ir el texto "WithContext":

using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using System.Threading.Tasks;
using static Infrastructure.InfrastructureConstants;
using static Infrastructure.OfferValidator;

namespace RepositorySQLServer.Repositories
{
    /// <summary>
    /// Repository to access CampaignOffer Table
    /// </summary>
    public class CampaignOfferRepository : EfRepository<CampaignOfferSQL>, ICampaignOfferRepository
    {
        /// <summary>
        /// Constructor
        /// </summary>
        /// <param name="configuration"></param>
        public CampaignOfferRepository(IConfiguration configuration) : base(configuration)
        {
        }

        /// <summary>
        /// Add new campaign offer with evolution.
        /// </summary>
        /// <param name="campaignOffer"></param>
        /// <param name="campaign"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public async Task<CampaignOfferSQL> AddWithEvolutionAsync(CampaignOfferSQL campaignOffer, CampaignSQL campaign)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return await AddWithEvolutionAsyncWithContext(_dbContext, campaignOffer, campaign);
            }
        }

        internal protected async Task<CampaignOfferSQL> AddWithEvolutionAsyncWithContext(SQLContext _dbContext, CampaignOfferSQL campaignOffer, CampaignSQL campaign)
        {
            using (var transaction = await _dbContext.Database.BeginTransactionAsync())
            {
                campaignOffer.Status = CampaignOfferStatusEnum.Created.ToString();

                if (campaignOffer.LaunchDate.ToUniversalTime() <= DateTime.Now.ToUniversalTime()
                        && campaignOffer.DueDate.ToUniversalTime() > DateTime.Now.ToUniversalTime())
                {
                    campaignOffer.Status = CampaignOfferStatusEnum.Published.ToString();
                }

                await _dbContext.CampaignOffer.AddAsync(campaignOffer);

                try
                {
                    await _dbContext.SaveChangesAsync();
                }
                catch
                {
                    transaction.Rollback();
                    throw;
                }

                var countryDelegation = campaign.CampaignGroup.CampaignGroupCountryDelegation.Select(cgcd => cgcd.CountryDelegation).FirstOrDefault();

                var evolution = new EvolutionSQL(campaignOffer.Id,
                    countryDelegation,
                    EntityTypeEnum.CampaignOffer,
                    "Campaign offer created",
                    DateTime.Now.ToUniversalTime(),
                    "OmegaAPI",
                    $"New offer created for campaign group: {campaign.CampaignGroup.SKU}",
                    null,
                    null);

                await _dbContext.EntitiesEvolutions.AddAsync(evolution);

                try
                {
                    await _dbContext.SaveChangesAsync();
                }
                catch
                {
                    transaction.Rollback();
                    throw;
                }

                transaction.Commit();
            }

            return campaignOffer;
        }

        /// <summary>
        /// Gets a Campaign Offer by Quote Id
        /// </summary>
        /// <param name="quoteId"></param>
        /// <param name="campaignOmegaId"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public async Task<CampaignOfferSQL> GetCampaignOfferByQuoteId(string quoteId, string campaignOmegaId)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return await GetCampaignOfferByQuoteIdWithContext(_dbContext, quoteId, campaignOmegaId);
            }
        }

        internal protected async Task<CampaignOfferSQL> GetCampaignOfferByQuoteIdWithContext(SQLContext _dbContext, string quoteId, string campaignOmegaId)
        {
            return await _dbContext.CampaignOffer
                    .Include(t => t.Pricings)
                    .Include(t => t.Campaign)
                    .ThenInclude(t => t.CampaignGroup.CampaignGroupCountryDelegation)
                    .ThenInclude(t => t.CountryDelegation)
                    .SingleOrDefaultAsync(x => x.QuoteId == quoteId && x.Campaign.OmegaId == campaignOmegaId);
        }

        /// <summary>
        /// Get campaign offers by List of Id
        /// </summary>
        /// <param name="ids"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public async Task<List<CampaignOfferSQL>> GetCampaignOfferByIds(List<int> ids)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return await GetCampaignOfferByIdsWithContext(_dbContext, ids);
            }
        }

        internal protected async Task<List<CampaignOfferSQL>> GetCampaignOfferByIdsWithContext(SQLContext _dbContext, List<int> ids)
        {
            return await _dbContext.CampaignOffer.Include(t => t.Pricings).Where(x => ids.Contains(x.Id)).ToListAsync();
        }

        /// <summary>
        /// Get Campaign Offers by campaign Id
        /// </summary>
        /// <param name="campaignOmegaId"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public async Task<List<CampaignOfferSQL>> GetCampaignOffersByCampaignId(string campaignOmegaId)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return await GetCampaignOffersByCampaignIdWithContext(_dbContext, campaignOmegaId);
            }
        }

        internal protected async Task<List<CampaignOfferSQL>> GetCampaignOffersByCampaignIdWithContext(SQLContext _dbContext, string campaignOmegaId)
        {
            return await _dbContext.CampaignOffer.Where(x => x.Campaign.OmegaId == campaignOmegaId).ToListAsync();
        }

        /// <summary>
        /// Updates a Campaign Offer adding a register in Evolution table
        /// </summary>
        /// <param name="offer"></param>
        /// <param name="action"></param>
        /// <param name="notes"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public async Task CancelWithEvolutionAsync(CampaignOfferSQL offer, string action, string notes)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                await CancelWithEvolutionAsyncWithContext(_dbContext, offer, action, notes);
            }
        }

        internal protected async Task CancelWithEvolutionAsyncWithContext(SQLContext _dbContext, CampaignOfferSQL offer, string action, string notes)
        {
            using (var transaction = await _dbContext.Database.BeginTransactionAsync())
            {
                var offerToUpdate = _dbContext.CampaignOffer.SingleOrDefault(x => x.Id == offer.Id);
                var previousStatus = offerToUpdate.Status;

                offerToUpdate.QuoteId = offer.QuoteId;

                offerToUpdate.Status = CampaignOfferStatusEnum.Cancelled.ToString();

                try
                {
                    await _dbContext.SaveChangesAsync();
                }
                catch
                {
                    transaction.Rollback();
                    throw;
                }

                var countryDelegation = offer.Campaign.CampaignGroup.CampaignGroupCountryDelegation.Select(cgcd => cgcd.CountryDelegation).FirstOrDefault();

                EvolutionSQL evolution = new EvolutionSQL(Convert.ToInt32(offer.Id),
                    countryDelegation,
                    EntityTypeEnum.CampaignOffer,
                    action,
                    DateTime.Now.ToUniversalTime(),
                    "CampaignOfferService",
                    notes,
                    previousStatus,
                    offer.Status);

                await _dbContext.EntitiesEvolutions.AddAsync(evolution);

                try
                {
                    await _dbContext.SaveChangesAsync();
                }
                catch
                {
                    transaction.Rollback();
                    throw;
                }

                transaction.Commit();
            }
        }

        /// <summary>
        /// Gets Campaign Offer by Id
        /// </summary>
        /// <param name="id"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public CampaignOfferSQL GetCampaignOfferById(int id)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return GetCampaignOfferByIdWithContext(_dbContext, id);
            }
        }

        internal protected CampaignOfferSQL GetCampaignOfferByIdWithContext(SQLContext _dbContext, int id)
        {
            return _dbContext.CampaignOffer.SingleOrDefault(x => x.Id == id);
        }

        /// <summary>
        /// Get campaign offer by sumbission Id and country delegation
        /// </summary>
        /// <param name="submissionId"></param>
        /// <param name="countryDelegationId"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public async Task<List<CampaignOfferSQL>> GetBySubmissionId(int submissionId, int countryDelegationId)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return await GetBySubmissionIdWithContext(_dbContext, submissionId, countryDelegationId);
            }
        }

        internal protected async Task<List<CampaignOfferSQL>> GetBySubmissionIdWithContext(SQLContext _dbContext, int submissionId, int countryDelegationId)
        {
            List<CampaignOfferSQL> campaignOffers = null;

            campaignOffers = await _dbContext.CampaignOffer
                    .Include(t => t.SubmissionCampaignOffer)
                        .ThenInclude(t => t.Submission)
                    .Include(t => t.Campaign)
                    .ThenInclude(t => t.CampaignGroup)
                    .ThenInclude(t => t.Car)
                    .ThenInclude(t => t.CampaignParent)
                    .Include(t => t.Campaign.CampaignGroup.CampaignGroupCountryDelegation)
                    .Where(x => x.SubmissionCampaignOffer.Submission.Id == submissionId && x.SubmissionCampaignOffer.Submission.CountryDelegation.Id == countryDelegationId).ToListAsync();

            return campaignOffers;
        }

        /// <summary>
        /// Save all the campaigns and the parent campaigns if applicable
        /// </summary>
        /// <param name="processSubmissionData"></param>
        /// <param name="action"></param>
        /// <param name="source"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public async Task<bool> ProcessSubmission(ProcessSubmissionData processSubmissionData, ActionEvolution action, string source)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return await ProcessSubmissionWithContext(_dbContext, processSubmissionData, action, source);
            }
        }

        internal protected async Task<bool> ProcessSubmissionWithContext(SQLContext _dbContext, ProcessSubmissionData processSubmissionData, ActionEvolution action, string source)
        {
            using (var transaction = _dbContext.Database.BeginTransaction())
            {
                var submissionObj = _dbContext.Submissions.Include(t => t.SubmissionCampaignOffers).ThenInclude(x => x.CampaignOffer).Single(p => p.Id == processSubmissionData.SubmissionId);
                switch (processSubmissionData.Status)
                {
                    case FeedStatus.Submitted:
                        throw new ArgumentException($"The status {processSubmissionData.Status} can't be set here", nameof(processSubmissionData.Status));
                    case FeedStatus.Processed:
                        submissionObj.Process();
                        break;
                    case FeedStatus.ProcessedKO:
                        submissionObj.ProcessResult(false);
                        break;
                    case FeedStatus.ProcessedOK:
                        submissionObj.ProcessResult(true);
                        break;
                    case FeedStatus.SubmissionError:
                        submissionObj.Error();
                        break;
                }

                submissionObj.ValidItems = processSubmissionData.ValidItems;

                foreach (var c in processSubmissionData.CampaignOffers)
                {

                    var campaignOfferSQL = _dbContext.CampaignOffer
                       .Single(p => p.Id == c.Id);

                    var previousStatus = campaignOfferSQL.Status;
                    campaignOfferSQL.Status = c.Status;

                    //Update submission campaign group
                    var campaignOfferSubmission = submissionObj.SubmissionCampaignOffers.SingleOrDefault(x => x.CampaignOffer.Id == c.Id);
                    if (campaignOfferSubmission != null)
                    {
                        campaignOfferSubmission.SetStatus(c.Status);
                    }

                    var evolutionsSQL = FillEvolutions(c, source, "Process Submission", action, campaignOfferSQL.Status, previousStatus);
                    _dbContext.EntitiesEvolutions.AddRange(evolutionsSQL);
                }

                try
                {
                    await _dbContext.SaveChangesAsync();
                }
                catch
                {
                    transaction.Rollback();
                    return false;
                }

                transaction.Commit();
            }

            return true;
        }

        /// <summary>
        /// Fill evolutions
        /// </summary>        
        /// <param name="entity"></param>
        /// <param name="source"></param>
        /// <param name="notes"></param>
        /// <param name="action"></param>
        /// <param name="statusTo"></param>
        /// <param name="statusFrom"></param>
        /// <returns></returns>
        private List<EvolutionSQL> FillEvolutions(CampaignOfferSQL entity, string source, string notes, ActionEvolution action, string statusTo = "", string statusFrom = "")
        {
            List<EvolutionSQL> result = new List<EvolutionSQL>();

            result.Add(new EvolutionSQL(entity.Id,
                null,
                EntityTypeEnum.CampaignOffer,
                action.Description,
                DateTime.Now.ToUniversalTime(),
                source,
                notes,
                statusFrom,
                statusTo));
            return result;
        }

        /// <summary>
        /// Get campaign offers by launch date
        /// </summary>
        /// <param name="newCampaignOffers"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public bool GetByLaunchDate(out List<CampaignOfferSQL> newCampaignOffers)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return GetByLaunchDateWithContext(_dbContext, out newCampaignOffers);
            }
        }

        internal protected bool GetByLaunchDateWithContext(SQLContext _dbContext, out List<CampaignOfferSQL> newCampaignOffers)
        {
            try
            {
                DateTime today = new DateTime();
                if (!DateTime.TryParse(DateTime.Now.ToString("yyyy-MM-dd"), out today))
                {
                    throw new ArgumentException("Error parsing date");
                }
                newCampaignOffers = _dbContext.CampaignOffer.Include(t => t.Campaign)
                            .Where(x => x.Campaign.ValidationStatus == CampaignMarketplaceStatus.Published.ToString() && x.Status == CampaignOfferStatusEnum.Created.ToString()
                                && x.LaunchDate <= DateTime.Now.ToUniversalTime() && x.DueDate >= today).ToList();
                return newCampaignOffers?.Count > 0;
            }
            catch
            {
                newCampaignOffers = null;
                return false;
            }
        }

        /// <summary>
		/// Get data offers (not cancelled) by campaign group id
		/// </summary>
		/// <param name="campaignGroupId"></param>
		/// <returns></returns>
        [ExcludeFromCodeCoverage]
        public async Task<List<DataCampaignOffer>> GetNoCancelledOffersByCampaignGroupId(int campaignGroupId)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return await GetNoCancelledOffersByCampaignGroupIdWithContext(_dbContext, campaignGroupId);
            }
        }

        internal protected async Task<List<DataCampaignOffer>> GetNoCancelledOffersByCampaignGroupIdWithContext(SQLContext _dbContext, int campaignGroupId)
        {
            var data = from o in _dbContext.CampaignOffer
                       where o.Campaign.CampaignGroup.Id == campaignGroupId
                       && o.Status != CampaignOfferStatusEnum.CancellationRequested.ToString()
                       && o.Status != CampaignOfferStatusEnum.CancelPendingToProcess.ToString()
                       && o.Status != CampaignOfferStatusEnum.Cancelled.ToString()
                       && o.Status != CampaignOfferStatusEnum.CancelError.ToString()
                       && o.Status != CampaignOfferStatusEnum.PublishingError.ToString()
                       select new DataCampaignOffer
                       {
                           DueDate = o.DueDate,
                           LaunchDate = o.LaunchDate,
                           Status = o.Status,
                           Identifier = o.QuoteId
                       };
            return await data.ToListAsync();
        }

        /// <summary>
        /// Get all offers by campaign group id (all statuses)
        /// </summary>
        /// <param name="campaignGroupId"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public async Task<List<DataCampaignOffer>> GetOffersByCampaignGroupId(int campaignGroupId)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return await GetOffersByCampaignGroupIdWithContext(_dbContext, campaignGroupId);
            }
        }

        internal protected async Task<List<DataCampaignOffer>> GetOffersByCampaignGroupIdWithContext(SQLContext _dbContext, int campaignGroupId)
        {
            var data = from o in _dbContext.CampaignOffer
                       where o.Campaign.CampaignGroup.Id == campaignGroupId
                       select new DataCampaignOffer
                       {
                           DueDate = o.DueDate,
                           LaunchDate = o.LaunchDate,
                           Status = o.Status,
                           Identifier = o.QuoteId
                       };
            return await data.ToListAsync();
        }

        /// <summary>
        /// Get data of campaigns by campaign group id
        /// </summary>
        /// <param name="campaignGroupId"></param>        
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public async Task<List<DataCampaignOffer>> GetCampaigsByCampaignGroupId(int campaignGroupId)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return await GetCampaigsByCampaignGroupIdWithContext(_dbContext, campaignGroupId);
            }
        }

        internal protected async Task<List<DataCampaignOffer>> GetCampaigsByCampaignGroupIdWithContext(SQLContext _dbContext, int campaignGroupId)
        {
            var data = from o in _dbContext.Campaigns
                       where o.CampaignGroup.Id == campaignGroupId
                       select new DataCampaignOffer
                       {
                           DueDate = o.DueDate,
                           LaunchDate = o.LaunchDate,
                           Status = o.ValidationStatus
                       };
            return await data.ToListAsync();
        }

        /// <summary>
        /// Get MarketplaceType by countryDelegationId
        /// </summary>
        /// <param name="countryDelegationId"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public async Task<string> GetMarketplaceTypeByCountryDelegationId(int countryDelegationId)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return await GetMarketplaceTypeByCountryDelegationIdWithContext(_dbContext, countryDelegationId);
            }
        }

        internal protected async Task<string> GetMarketplaceTypeByCountryDelegationIdWithContext(SQLContext _dbContext, int countryDelegationId)
        {
            var data = from o in _dbContext.CountryDelegations
                       where o.Id == countryDelegationId
                       select o.MarketplaceDelegation.Name;

            return await data.FirstOrDefaultAsync();
        }

        /// <summary>
        /// Get offers by due date
        /// </summary>
        /// <param name="campaignOffersToCancel"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public bool GetByDueDate(out List<CampaignOfferSQL> campaignOffersToCancel)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return GetByDueDateWithContext(_dbContext, out campaignOffersToCancel);
            }
        }

        internal protected bool GetByDueDateWithContext(SQLContext _dbContext, out List<CampaignOfferSQL> campaignOffersToCancel)
        {
            try
            {
                DateTime today = new DateTime();
                if (!DateTime.TryParse(DateTime.Now.ToString("yyyy-MM-dd"), out today))
                {
                    throw new ArgumentException("Error parsing date");
                }
                campaignOffersToCancel = _dbContext.CampaignOffer.Include(t => t.Campaign)
                            .Where(x => x.Campaign.ValidationStatus == CampaignMarketplaceStatus.Published.ToString() && x.Status == CampaignOfferStatusEnum.Published.ToString()
                                && x.DueDate < today).ToList();
                return campaignOffersToCancel?.Count > 0;
            }
            catch
            {
                campaignOffersToCancel = null;
                return false;
            }
        }
    }
}
