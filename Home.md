Tengo esta clase en el repository:

using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
using Ald.Omega.Dispatcher.Domain.Helpers;
using Omega.Business.Extensions;
using Infrastructure;
using Infrastructure.Exceptions;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Omega.Business;
using Ald.Omega.Dispatcher.Domain.Views;

namespace RepositorySQLServer.Repositories
{
    /// <summary>
    /// Request
    /// </summary>
    public class RequestRepository : EfRepository<RequestSQL>, IRequestRepository
    {
        /// <summary>
        /// Constructor
        /// </summary>
        /// <param name="configuration"></param>
        public RequestRepository(IConfiguration configuration) : base(configuration)
        {

        }

        public async Task<List<RequestDataReview>> GetErroredRequests(ErroredRequestsData requestsData)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return await GetErroredRequests_WithContext(_dbContext, requestsData);
            }
        }

        public async Task<List<RequestDataReview>> GetErroredRequests_WithContext(SQLContext _dbContext, ErroredRequestsData requestsData)
        {
            var data = (from req in _dbContext.Requests
                        join cd2 in _dbContext.CountryDelegations on req.CountryDelegation.Id equals cd2.Id
                        join mkd2 in _dbContext.MarketplaceDelegations on cd2.MarketplaceDelegation.Id equals mkd2.Id
                        join c in _dbContext.Campaigns on req.EntityId equals c.Id.ToString()
                        join country in _dbContext.Countries on c.Country.Id equals country.Id
                        join owner in _dbContext.Owners on country.Owner.Id equals owner.Id
                        join cg in _dbContext.CampaignGroup.Include(x => x.PricingGroups) on c.CampaignGroup.Id equals cg.Id
                        join cgcd in _dbContext.CampaignGroupCountryDelegation on cg.Id equals cgcd.CampaignGroup.Id
                        join ca in _dbContext.Car on cg.Car.Id equals ca.Id
                        join cd in _dbContext.CountryDelegations on cgcd.CountryDelegation.Id equals cd.Id
                        join mkd in _dbContext.MarketplaceDelegations on cd.MarketplaceDelegation.Id equals mkd.Id
                        where
                            mkd.MarketplaceId == requestsData.MarketplaceId
                            && mkd2.MarketplaceId == requestsData.MarketplaceId
                            && requestsData.CampaignsId.Contains(c.Id)
                            && req.EntityType == EntityTypeEnum.Campaign
                            && owner.CountryCode == requestsData.CountryCode
                        orderby c.Id descending
                        select new RequestDataReview
                        {
                            Request = req,
                            CampaignGroupCountryDelegation = cgcd,
                        }).AsQueryable();

            switch (requestsData.ErrorType)
            {
                case RequestErrorTypeEnum.PublishingError:
                    data = data.Where(s => s.CampaignGroupCountryDelegation.PublicationStatus == requestsData.ErrorType.ToString()
                                            && s.Request.RequestType == RequestTypeEnum.SubmitCampaign);

                    break;
                case RequestErrorTypeEnum.CancelError:
                    data = data.Where(s => s.CampaignGroupCountryDelegation.PublicationStatus == requestsData.ErrorType.ToString()
                                            && s.Request.RequestType == RequestTypeEnum.CancelCampaign);

                    break;
                case RequestErrorTypeEnum.SoldWithError:
                    data = data.Where(s => s.CampaignGroupCountryDelegation.SoldWithError
                                            && s.Request.RequestType == RequestTypeEnum.CampaignCloseOperation);
                    break;
            }

            var groupedRequest = await data.GroupBy(x => new { x.Request.EntityId, x.Request.CountryDelegation.MarketplaceDelegation.MarketplaceId })
                                             .Select(g => g.OrderByDescending(x => x.Request.Date)
                                                            .FirstOrDefault()
                                                    )
                                             .ToListAsync();

            return groupedRequest.Select(x => new RequestDataReview
            {
                Request = x.Request,
                CampaignGroupCountryDelegation = x.CampaignGroupCountryDelegation,
            }).ToList();
        }

        public CampaignErroredResultData SolveErroredRequest(RequestDataReview requestDataReview, RequestErrorTypeEnum errorType, string marketplaceId)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return SolveErroredRequest_WithContext(_dbContext, requestDataReview, errorType, marketplaceId);
            }
        }

        public CampaignErroredResultData SolveErroredRequest_WithContext(SQLContext _dbContext, RequestDataReview requestDataReview, RequestErrorTypeEnum errorType, string marketplaceId)
        {
            _dbContext.Attach(requestDataReview.Request);
            _dbContext.Attach(requestDataReview.CampaignGroupCountryDelegation);

            switch (errorType)
            {
                case RequestErrorTypeEnum.PublishingError:
                    requestDataReview.CampaignGroupCountryDelegation.CorrectPublishingError();
                    break;

                case RequestErrorTypeEnum.SoldWithError:
                    requestDataReview.CampaignGroupCountryDelegation.CancelSoldWithError();
                    break;
                case RequestErrorTypeEnum.CancelError:
                default:
                    break;
            }

            requestDataReview.Request.Open();

            _dbContext.SaveChanges();

            return new CampaignErroredResultData
            {
                Id = requestDataReview?.Request?.EntityId,
                MarketplaceId = marketplaceId,
                Result = true,
                Error = string.Empty
            };
        }

        /// <summary>
        /// Get pending request
        /// Remove all request to modify campaigns or change stock over groups pending to publish (only are valids cancelled and published)
        /// Remove all request to change stock/price campaigns over groups pending to publish
        /// </summary>
        /// <param name="marketplaceType">We need too get the pending request for this marketplace type only</param>
        /// <returns></returns>
        public List<RequestData> GetPendingRequest(string marketplaceType)
        {
            if (string.IsNullOrWhiteSpace(marketplaceType))
            {
                throw new ArgumentException($"'{nameof(marketplaceType)}' cannot be null or whitespace", nameof(marketplaceType));
            }

            List<EntityStatusHelper> campaignGroupCountryDelegationsAndOffersInRequests = new List<EntityStatusHelper>();
            List<RequestData> requestList = null;
            try
            {
                using (var _dbContext = new SQLContext(connectionString))
                {

                    //The old request are removed (30 days)
                    DateTime DateToCompareTo = DateTime.Now.AddDays(-30);
                    //List with all pending requests
                    var requestListAux = _dbContext.Requests.Where(x => !x.Status && x.Date > DateToCompareTo
                    )
                    .OrderBy(p => p.Date).AsQueryable();
                    if (marketplaceType == MarketplaceTypeEnum.Amz.Code)
                    {
                        requestListAux = requestListAux.Where(x => x.CountryDelegation.MarketplaceDelegation.CarMarketplace.MarketplaceType == MarketplaceTypeEnum.Amz.Code).AsQueryable();
                    }
                    else
                    {
                        requestListAux = requestListAux.Where(x => x.CountryDelegation.MarketplaceDelegation.CarMarketplace.MarketplaceType != MarketplaceTypeEnum.Amz.Code).AsQueryable();
                    }
                    requestList = requestListAux.Select(p => new RequestData()
                    {
                        CountryDelegationId = p.CountryDelegation.Id,
                        NumberAttempts = p.NumberAttempts,
                        Date = p.Date,
                        EntityId = p.EntityId,
                        EntityTypeCode = p.EntityType.Code,
                        Id = p.Id,
                        MarketplaceType = p.CountryDelegation.MarketplaceDelegation.CarMarketplace.MarketplaceType,
                        RequestTypeCode = p.RequestType.Code,
                        Status = p.Status,
                        FieldInfo1 = p.FieldInfo1,
                        FieldInfo2 = p.FieldInfo2,
                        BatchId = p.Batch.Id
                    }).AsNoTracking().ToList();
                }
            }
            catch (Exception ex)
            {
                throw new GetRequestException($"Error getting request information from {marketplaceType}", marketplaceType, ex);
            }

            var campaignRequestIds = requestList.Where(x => x.EntityTypeCode == EntityTypeEnum.Campaign.Code).Select(y => y.EntityId).ToList();
            var campaignOffersRequestIds = requestList.Where(x => x.EntityTypeCode == EntityTypeEnum.CampaignOffer.Code).Select(y => y.EntityId).ToList();

            using (var _dbContext = new SQLContext(connectionString))
            {
                if (campaignRequestIds?.Any() ?? false)
                {
                    var campaignGroupCountryDelegationsInRequests = (from c in _dbContext.Campaigns
                                                                     join cg in _dbContext.CampaignGroup on c.CampaignGroup.Id equals cg.Id
                                                                     join cgcd in _dbContext.CampaignGroupCountryDelegation on cg.Id equals cgcd.CampaignGroup.Id
                                                                     where campaignRequestIds.Contains(c.Id.ToString())
                                                                     select new EntityStatusHelper()
                                                                     {
                                                                         Id = c.Id,
                                                                         GroupStatus = cgcd.PublicationStatus,
                                                                         CountryDelegationId = cgcd.CountryDelegation.Id,
                                                                         CampaignStatus = c.ValidationStatus
                                                                     }).ToList();

                    if (campaignGroupCountryDelegationsInRequests?.Any() ?? false)
                    {
                        campaignGroupCountryDelegationsAndOffersInRequests.AddRange(campaignGroupCountryDelegationsInRequests);
                    }
                }
                if (campaignOffersRequestIds?.Any() ?? false)
                {
                    //List of campaign offers in requests
                    var campaignOffersInRequests = _dbContext.CampaignOffer
                        .Where(x => campaignOffersRequestIds.Contains(x.Id.ToString()))
                        .Select(x => new EntityStatusHelper()
                        {
                            Id = x.Id,
                            OfferStatus = x.Status
                        }).ToList();
                    if (campaignOffersInRequests != null)
                    {
                        campaignGroupCountryDelegationsAndOffersInRequests.AddRange(campaignOffersInRequests);
                    }
                }
            }
            //Clean invalid requests due to their campaign status and request type
            requestList = new RequestsCleaner(requestList, campaignGroupCountryDelegationsAndOffersInRequests).CleanRequests();
            return requestList.Take(50).ToList();
        }


        /// <summary>
        /// Process a list of requests
        /// </summary>
        /// <param name="requestsId"></param>
        public void RequestsProcessed(List<int> requestsId)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                var actualRequests = _dbContext.Requests.Where(t => requestsId.Contains(t.Id));
                foreach (var requestId in requestsId)
                {
                    var actualRequest = actualRequests.Single(t => t.Id == requestId);
                    actualRequest.Processed();
                }
                _dbContext.SaveChanges();
            }
        }
        /// <summary>
        /// Add number of
        /// </summary>
        /// <param name="requests"></param>
        /// <param name="closeRequests">Force to close request</param>		
        public void AddNumberAttemptsRequest(List<RequestData> requests, bool closeRequests = false)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                foreach (var request in requests)
                {
                    //From data base
                    var actualDatabaseRequest = _dbContext.Requests.Single(t => t.Id == request.Id);
                    if (closeRequests)
                    {
                        actualDatabaseRequest.SetAttemps(3);
                    }
                    else
                    {
                        actualDatabaseRequest.IncreseAttempt();
                        //Memory assignment
                        request.NumberAttempts = actualDatabaseRequest.NumberAttempts;
                    }
                    if (actualDatabaseRequest.NumberAttempts >= 3)
                    {
                        actualDatabaseRequest.Processed();
                        //Memory assignment
                        request.Status = actualDatabaseRequest.Status;
                    }
                }
                _dbContext.SaveChanges();
            }
        }
        /// <summary>
        /// Notify Requests
        /// </summary>
        /// <param name="requests"></param>
        /// <param name="email"></param>
        public void NotifyRequests(List<RequestSQL> requests, EmailSQL email)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                foreach (var request in requests)
                {
                    var actualRequest = _dbContext.Requests.Single(t => t.Id == request.Id);
                    actualRequest.Notify();
                }

                _dbContext.Email.Add(email);
                _dbContext.SaveChanges();
            }
        }
        /// <summary>
        /// Get Failed Requests
        /// </summary>
        /// <returns></returns>
        public async Task<List<EntityLiteInfoSQL>> GetFailedRequest(bool includeNotifiedRequest = false)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                IQueryable<RequestSQL> query = GetFailedRequest(includeNotifiedRequest, _dbContext);

                var result = await query.OrderBy(p => p.Date).Select(x => new EntityLiteInfoSQL
                {
                    EntityId = x.EntityId,
                    EntityType = x.EntityType.Description,
                    RequestTypeName = x.RequestType.Description,
                    Owner = x.CountryDelegation.Owner.CountryCode
                }).ToListAsync();
                return result;
            }
        }
        /// <summary>
        /// Get Failed Requests
        /// </summary>
        /// <returns></returns>
        public async Task<int> GetFailedRequestCount(bool includeNotifiedRequest = false)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                IQueryable<RequestSQL> query = GetFailedRequest(includeNotifiedRequest, _dbContext);
                return await query.CountAsync();
            }
        }

        private IQueryable<RequestSQL> GetFailedRequest(bool includeNotifiedRequest, SQLContext _dbContext)
        {
            var query = _dbContext.Requests.Where(x => x.Status && x.NumberAttempts == 3).AsQueryable();
            if (!includeNotifiedRequest)
            {
                query = query.Where(x => !x.Notified);
            }

            return query;
        }

        /// <summary>
        /// Get count Pending Requests for more than 1 hour
        /// </summary>
        /// <returns></returns>
        public async Task<int> GetCountPendingRequests()
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                var count = await (from r in _dbContext.Requests
                                   join ca in _dbContext.Campaigns on r.EntityId equals ca.Id.ToString()
                                   into campaignRequests
                                   from cr in campaignRequests.DefaultIfEmpty()
                                   where !r.Status && r.Date < DateTime.Now.AddHours(-1) && cr.LaunchDate < DateTime.Now
                                   select 1).CountAsync();

                return count;
            }
        }
        /// <summary>
        /// Get Pending Requests for more than 1 hour
        /// </summary>
        /// <returns></returns>
        public async Task<List<EntityLiteInfoSQL>> GetTopPendingRequests()
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                var result = await (from r in _dbContext.Requests
                                    join ca in _dbContext.Campaigns on r.EntityId equals ca.Id.ToString()
                                    into campaignRequests
                                    from cr in campaignRequests.DefaultIfEmpty()
                                    where !r.Status && r.Date < DateTime.Now.AddHours(-1) && cr.LaunchDate < DateTime.Now
                                    select new EntityLiteInfoSQL
                                    {
                                        EntityId = r.EntityId,
                                        EntityType = r.EntityType.Description,
                                        RequestTypeName = r.RequestType.Description,
                                        Owner = r.CountryDelegation.Owner.CountryCode
                                    }).ToListAsync();
                return result;
            }
        }

        /// <summary>
        /// Return a list of request that belong to a submission
        /// </summary>
        /// <param name="submissionId"></param>
        /// <returns></returns>
        public async Task<List<RequestSQL>> GetBySubmissionIdAsync(int submissionId)
        {
            List<RequestSQL> requests = null;

            using (var _dbContext = new SQLContext(connectionString))
            {
                requests = await _dbContext.Requests.Where(x => x.Submission.Id == submissionId).ToListAsync();
            }

            return requests;
        }

        /// <summary>
        /// Get campaign/order list of requests of an entity type.
        /// Display the last request first.
        /// </summary>
        /// <param name="entityType"></param>
        /// <param name="id"></param>
        /// <returns></returns>
        public async Task<RequestSQL> GetEntityRequests(int entityType, int id)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                try
                {
                    return await _dbContext.Requests
                        .Include(x => x.CountryDelegation)
                        .ThenInclude(y => y.Owner)
                        .Include(x => x.Submission)
                        .Include(x => x.EntityType)
                        .Include(x => x.RequestType)
                        .FirstOrDefaultAsync(t => t.Id == id);
                }
                catch (Exception)
                {
                    throw;
                }
            }
        }

        /// <summary>
        /// Get campaign/order list of requests of an entity type by id.
        /// Display the last request first.
        /// </summary>
        /// <param name="entityId"></param>
        /// <param name="owners">Owners with access</param>
        /// <param name="isAdmin">IsAdmin</param>
        /// <param name="entityType"></param>
        /// <param name="offset"></param>
        /// <param name="elementsNumber"></param>
        /// <returns></returns>
        public async Task<PagedResult<RequestConsole>> GetEntityRequestsById(string entityId, List<string> owners, bool isAdmin, int entityType, int? offset, int? elementsNumber)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                try
                {
                    var auxResult = _dbContext.Requests.Include(p => p.EntityType).Include(x => x.RequestType).Include(x => x.Submission).Include(x => x.CountryDelegation).ThenInclude(y => y.Owner)
                        .Where(t => t.EntityId == entityId && t.EntityType.Code == entityType)
                        .OrderByDescending(t => t.Date).AsQueryable();


                    if (!isAdmin)
                    {
                        if (owners?.Any() ?? false)
                        {
                            auxResult = auxResult.Where(t => owners.Contains(t.CountryDelegation.Owner.CountryCode)).AsQueryable();
                        }
                        else
                        {
                            return new PagedResult<RequestConsole>()
                            {
                                CurrentPage = 1,
                                PageSize = 10,
                                RowCount = 0,
                                Results = null
                            };
                        }
                    }



                    var paginatedResult = new PagedResult<RequestConsole>();
                    var result = await auxResult.Select(x => new RequestConsole
                    {
                        Id = x.Id,
                        RequestTypeId = x.RequestType.Code,
                        SubmissionId = x.Submission.Id,
                        MarketplaceId = x.CountryDelegation.MarketplaceDelegation.MarketplaceId,
                        EntityId = x.EntityId,
                        Date = x.Date,
                        Status = x.Status,
                        NumberAttempts = x.NumberAttempts,
                        Notified = x.Notified,
                        FieldInfo1 = x.FieldInfo1,
                        FieldInfo2 = x.FieldInfo2,
                        EntityTypeId = x.EntityType.Code,
                        CountryName = x.CountryDelegation.Owner.Name
                    }).Skip(offset.Value).Take(elementsNumber.Value).ToListAsync();

                    if (result != null)
                        result.ForEach(x => x.MarketplaceId = Encrypter.Decrytp(x.MarketplaceId));

                    if (elementsNumber.Value > 0)
                    {
                        var page = offset.Value / elementsNumber.Value;
                        paginatedResult = new PagedResult<RequestConsole>()
                        {
                            CurrentPage = page < 1 ? 1 : page,
                            PageSize = elementsNumber.Value > 0 ? elementsNumber.Value : 10,
                            RowCount = auxResult.Count(),
                            Results = result
                        };
                    }
                    else
                    {
                        paginatedResult.Results = result;
                    }
                    return paginatedResult;
                }
                catch (Exception)
                {
                    throw;
                }
            }
        }

        /// <summary>
        /// Open Request
        /// </summary>
        /// <param name="id"></param>
        /// <param name="entityType"></param>
        public void OpenRequest(int id, string entityType)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {

                var requestToUpdate = _dbContext.Requests.Include(x => x.EntityType).SingleOrDefault(t => t.Id == id);

                if (requestToUpdate.EntityType.Description != entityType)
                    throw new Exception("Diferent entity type selected");

                requestToUpdate.Open();


                _dbContext.SaveChanges();

            }
        }

        /// <summary>
        /// Close Request
        /// </summary>
        /// <param name="id"></param>
        /// <param name="entityType"></param>
        public void CloseRequest(int id, string entityType)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {

                var requestToUpdate = _dbContext.Requests.Include(x => x.EntityType).SingleOrDefault(t => t.Id == id);

                if (requestToUpdate.EntityType.Description != entityType)
                    throw new Exception("Diferent entity type selected");

                requestToUpdate.Processed();

                _dbContext.SaveChanges();

            }
        }

        /// <summary>
        /// Count requests repeated some times
        /// </summary>
        /// <param name="repeats"></param>
        public int CountRequestsRepeated(int repeats)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {

                var requestsGrouped = _dbContext.Requests.Select(x => new { x.EntityId, EntityTypeId = x.EntityType.Code, RequestTypeId = x.RequestType.Code }).ToList().GroupBy(x => new { x.EntityId, x.EntityTypeId, x.RequestTypeId });

                var requestsRepeated = requestsGrouped.Where(x => x.Count() > repeats).Count();

                return requestsRepeated;
            }
        }


    }
}

de la que quiero hacer tests L0 para los métodos GetErroredRequests_WithContext y SolveErroredRequest_WithContext

Tengo preparada la clase de test:

{
    [Trait("Level", "L0")]
    [ExcludeFromCodeCoverage]
    public class RequestRepositoryTest_L0
    {
        private readonly IConfiguration _configuration;
        private readonly Mock<RequestRepository> _requestRepository;

        public RequestRepositoryTest_L0()
        {
            _requestRepository = new Mock<RequestRepository>(_configuration);
        }

        [Fact]
        public void SolveErroredRequest_WithContext()
        {
            
        }
    }