
Te paso las clases que se usan:

using Omega.Business.Extensions;
using System;
using System.Collections.Generic;
using System.Linq;
using static Infrastructure.InfrastructureConstants;

namespace Ald.Omega.Dispatcher.Domain
{

    public record SimplyCampaignSQL
    {
        /// <summary>
        /// Internal omegaId
        /// </summary>
        public required string OmegaId { get; init; }
        /// <summary>
        /// Validation Status
        /// </summary>
        public required string ValidationStatus { get; init; }
        /// <summary>
        /// Is published
        /// </summary>
        public bool IsPublished
        {
            get
            {
                return ValidationStatus==CampaignStatus.Created.ToString() && PublicationStatus.Contains(CampaignMarketplaceStatus.Published.ToString());
            }
        }
        /// <summary>
        /// Current publication status in the marketplaces
        /// </summary>
        public IEnumerable<string> PublicationStatus
        {
            get
            {
                return SimplyCampaignGroupCountryDelegations?.Any() ?? false ? SimplyCampaignGroupCountryDelegations.ToList().Select(p => p.PublicationStatus).ToList() : null;
            }
        }
        /// <summary>
        /// It's a draft
        /// </summary>
        public required bool Draft { get; init; }
        /// <summary>
        /// Current stock
        /// </summary>
        public required int StockQuantity { get; init; }
        /// <summary>
        /// Internal id
        /// </summary>
        public required int Id { get; init; }
        /// <summary>
        /// Owner country code
        /// </summary>
        public required string OwnerCountryCode { get; init; }

		/// <summary>
		/// Owner subscription code
		/// </summary>
		public required string OwnerSubscription{ get; init; }
		/// <summary>
		/// Campaign Group Id
		/// </summary>
		public required int CampaignGroupId { get; init; }
        /// <summary>
        /// Campaign parent id
        /// </summary>
        public required int CampaignParentId { get; init; }
        /// <summary>
        /// Carmarketplaces types. Computed
        /// </summary>
        public IEnumerable<string> CampaignMarketplacesTypes
        {
            get
            {
                return SimplyCampaignGroupCountryDelegations?.Any() ?? false ? SimplyCampaignGroupCountryDelegations.ToList().Select(p => p.MarketplaceType).ToList() : null;
            }
        }
        /// <summary>
        /// Related Country group delegations
        /// </summary>
        public required IEnumerable<SimplyCampaignGroupCountryDelegation> SimplyCampaignGroupCountryDelegations { get; set; }
        /// <summary>
        /// The related group was sold - > Campaign Marketplace validation
        /// </summary>
        public required bool Sold { get; init; }
        /// <summary>
        /// Plate number - > Campaign Marketplace validation
        /// </summary>
        public required string PlateNumber { get; init; }
        /// <summary>
        /// Important -> Not from database
        /// </summary>
        public IEnumerable<ImageSQL> Images { get; internal set; }

        public void SetImages(IEnumerable<ImageSQL> images)
        {
            this.Images = images;
        }
        /// <summary>
        /// Allow change stock
        /// If the campaign is Created and if in some marketplace is Published or Cancelled (The Cancelled could be reactivated)
        /// If the group is not sold
        /// </summary>
        public bool AllowChangeData
        {
            get
            {
                var result = !Sold && ValidationStatus == CampaignStatus.Created.ToString();
                var countryGroups = SimplyCampaignGroupCountryDelegations.Select(p => CampaignMarketplaceStatus.New(p.PublicationStatus));
                return result & new StatusSecurity(Sold, ValidationStatus,countryGroups.ToList()).AllowModify;               
             }
        }
		/// <summary>
		/// Allow change stock
		/// If the campaign is Created and if in some marketplace is Published or Cancelled (The Cancelled could be reactivated)
		/// If the group is not sold
		/// </summary>
		public bool AllowChangeDataByMarketplace(string marketplaceId)
		{
			var result = !Sold && ValidationStatus == CampaignStatus.Created.ToString();
			return result;
		}
		/// <summary>
		/// Allow update dates
		/// If the campaign is Created and not sold
		/// If the group is not sold
		/// </summary>
		public bool AllowUpdateDates
        {
            get
            {
                var result = !Sold && ValidationStatus == CampaignStatus.Created.ToString();
                return result;
            }
        }
        /// <summary>
        /// Campaign country Id
        /// </summary>
        public required string CampaignCountryId { get; init; }
        public required string CountryCountryCode { get; init; }

        /// <summary>
        /// Allow cancellation
        /// Not sold, all marketplaces published, publishedError or Cancelled       
        /// </summary>
        public bool AllowCampaignCancellation
        {
            get
            {
                var countryGroups = SimplyCampaignGroupCountryDelegations.Select(p => CampaignMarketplaceStatus.New(p.PublicationStatus));
                return new StatusSecurity(Sold, ValidationStatus, countryGroups.ToList()).AllowCampaignCancellation;
            }

        }
        public string AllowCloseOperation
        {
            get
            {

                if (ValidationStatus != CampaignStatus.Created.ToString())
                {
                    return "Wrong Validation Status";
                }              
                if (Sold)
                {
                    return "Already sold";
                }
                var countryGroups = SimplyCampaignGroupCountryDelegations.Select(p => CampaignMarketplaceStatus.New(p.PublicationStatus));
                if (!new StatusSecurity(Sold, ValidationStatus, countryGroups.ToList()).AllowCloseOperation)
                    return "No active marketplaces to send the sold information";

                return null;
            }
        }
		

		/// <summary>
		/// Represents the information required to be used in the checkid (pricing, stock, etc)
		/// </summary>
		public class SimplyCampaignGroupCountryDelegation
        {
            /// <summary>
            /// PublicationStatus
            /// </summary>
            public string PublicationStatus { get; set; }
            /// <summary>
            /// MarketplaceType
            /// </summary>
            public string MarketplaceType { get; set; }
            /// <summary>
            /// Country delegation id
            /// </summary>
            public int CountryDelegationId { get; set; }

            /// <summary>
            /// Allow cancel marketplace if it's published or cancelError
            /// </summary>
            public bool AllowCancelMarketplace
            {
                get
                {
                    return
                    PublicationStatus == CampaignMarketplaceStatus.Published.ToString() ||
                    PublicationStatus == CampaignMarketplaceStatus.CancelError.ToString();
                }
            }
            /// <summary>
            /// If the marketplace exists, can be posted if it's cancelled or Publishing Error
            /// </summary>
            public bool AllowPostMarketplace
            {
                get
                {
                    return
                   PublicationStatus == CampaignMarketplaceStatus.Cancelled.ToString() ||
                   PublicationStatus == CampaignMarketplaceStatus.PublishingError.ToString();
                }
            }
            /// <summary>
            /// The pricings can only be modified when the campaign status in at least one marketplace is Published or ¿Cancelled?
            /// </summary>
            public bool AllowPutPricing
            {
                get
                {
                    return PublicationStatus == CampaignMarketplaceStatus.Published.ToString() ||
                    PublicationStatus == CampaignMarketplaceStatus.Cancelled.ToString() ||
					PublicationStatus == CampaignMarketplaceStatus.UpdatingCampaign.ToString();
                }
            }
            /// <summary>
            /// MarketplaceId to know status each one
            /// </summary>
			public string MarketplaceId { get; set; }
		}
    }
    
    public class CampaignSQLData
    {
        public List<CampaignMarketplaceStatus> CountryGroups { get; set; }
        public bool Sold { get; set; }
        public CampaignSQL Campaign { get; set; }
        /// <summary>
        /// Related Country group delegations
        /// </summary>
        public IEnumerable<SimplyCampaignGroupCountryDelegationCancellation> SimplyCampaignGroupCountryDelegations { get; set; }
        public int CampaignGroupId { get; set; }
        public List<CampaignOfferSQL> CampaignOffers { get; set; }
        public int OwnerId { get; set; }

        /// <summary>
        /// Represents the information required to be used in the checkid (pricing, stock, etc)
        /// </summary>
        public class SimplyCampaignGroupCountryDelegationCancellation : SimplyCampaignSQL.SimplyCampaignGroupCountryDelegation
        {
            public CountryDelegationSQL CountryDelegation { get; set; }
        }
    }

    public class CampaignImagesData
    {
		public CampaignImagesData(string validationStatus, int id, bool draft, IEnumerable<CampaignGroupCountryDelegationImagesData> campaignGroupCountryDelegations, string omegaId, DateTime? launchDate, int ownerId, int campaignGroupId, string campaignGroupSKU, string ownerCode, string campaignCountryId, string countryCode, string errorDetail, string parentSKU, IEnumerable<CampaignGroupCountryDelegationImagesData> campaignParentCountryDelegations, string ownerSubscriptionFilter, DateTime? dueDate)
		{
			ValidationStatus = validationStatus;
			Id = id;
			Draft = draft;
			CampaignGroupCountryDelegations = campaignGroupCountryDelegations;
			OmegaId = omegaId;
			LaunchDate = launchDate;
			OwnerId = ownerId;
			CampaignGroupId = campaignGroupId;
			CampaignGroupSKU = campaignGroupSKU;
			OwnerCode = ownerCode;
			CampaignCountryId = campaignCountryId;
			CountryCode = countryCode;
			ErrorDetail = errorDetail;
			ParentSKU = parentSKU;
			CampaignParentCountryDelegations = campaignParentCountryDelegations;
			OwnerSubscriptionFilter = ownerSubscriptionFilter;
			DueDate = dueDate;
		}

		public string ValidationStatus { get; internal set; }
        public int Id { get; internal set; }
        public bool Draft { get; internal set; }
        public IEnumerable<CampaignGroupCountryDelegationImagesData> CampaignGroupCountryDelegations { get; internal set; }
        public string OmegaId { get; internal set; }
        public DateTime? LaunchDate { get; internal set; }
        public int OwnerId { get; internal set; }
        public int CampaignGroupId { get; internal set; }
        public string CampaignGroupSKU { get; internal set; }
        public string OwnerCode { get; internal set; }
        public string CampaignCountryId { get; internal set; }
        public string CountryCode { get; internal set; }
        public string ErrorDetail { get; internal set; }
        public string ParentSKU { get; internal set; }
        public IEnumerable<CampaignGroupCountryDelegationImagesData> CampaignParentCountryDelegations { get; internal set; }
		public string OwnerSubscriptionFilter { get; internal set; }
		public DateTime? DueDate { get; internal set; }

		public void SetValidationStatus(CampaignStatus validationStatus)
		{
            this.ValidationStatus = validationStatus.ToString();
		}

		public class CampaignGroupCountryDelegationImagesData
        {
            public int CountryDelegationId { get; set; }
            public string PublicationStatus { get; set; }
            public string PublicationErrorDetail { get; set; }
            public string SubmissionError { get; set; }
            public DateTime? PublicationDate { get; set; }
            public string ExternalId { get; set; }
            public string MarketplaceId { get; set; }

            public void Create(DateTime? launchDate)
            {
                if (launchDate.HasValue && launchDate.Value > DateTime.UtcNow)
                    PublicationStatus = CampaignMarketplaceStatus.Waiting.ToString();
                else
                    PublicationStatus = CampaignMarketplaceStatus.Created.ToString();
            }
        }
    }
    public class CampaignDetailSQL
    {
        /// <summary>
        /// Internal omegaId
        /// </summary>
        public string OmegaId { get; set; }
        /// <summary>
        /// Validation Status
        /// </summary>
        public string ValidationStatus { get; set; }
        public string FullStatus
        {
            get
            {
                if (PublicationStatus?.Any(x => x == CampaignMarketplaceStatus.Published.ToString()) ?? false)
                {
                    return CampaignMarketplaceStatus.Published.ToString();
                }
                else
                {
                    if (PublicationStatus?.All(x => x == CampaignMarketplaceStatus.PublishingError.ToString()) ?? false)
                    {
                        return CampaignMarketplaceStatus.PublishingError.ToString();
                    }
                    return ValidationStatus;
                }
            }
        }       
        /// <summary>
        /// Current publication status in the marketplaces
        /// </summary>
        private IEnumerable<string> PublicationStatus
        {
            get
            {
                return SimplyCampaignGroupCountryDelegations?.Any() ?? false ? SimplyCampaignGroupCountryDelegations.ToList().Select(p => p.PublicationStatus).ToList() : null;
            }
        }
        /// <summary>
        /// It's a draft
        /// </summary>
        public bool Draft { get; set; }
        /// <summary>
        /// Current stock
        /// </summary>
        public int StockQuantity { get; set; }    
        /// <summary>
        /// Owner country code
        /// </summary>
        public string OwnerCountryCode { get; set; }
        /// <summary>
        /// Campaign Group Id
        /// </summary>
        public int CampaignGroupId { get; set; }
        /// <summary>
       
        /// <summary>
        /// Related Country group delegations
        /// </summary>
        public IEnumerable<CampaignGroupCountryDelegationDetail> SimplyCampaignGroupCountryDelegations { get; set; }
        /// <summary>
        /// The related group was sold - > Campaign Marketplace validation
        /// </summary>
        public bool Sold { get; set; }  
       
        public int? StockCountryQuantity { get; set; }
        public string CampaignParentSKU { get; set; }
        public string ErrorDetail { get; set; }
        public DateTime CreationDate { get; set; }
        public DateTime ModificationDate { get; set; }

        /// <summary>
        /// Represents the information required to be used in the checkid (pricing, stock, etc)
        /// </summary>
        public class CampaignGroupCountryDelegationDetail
        {
            /// <summary>
            /// PublicationStatus
            /// </summary>
            public string PublicationStatus { get; set; }
            /// <summary>
            /// MarketplaceType
            /// </summary>
            public string MarketplaceType { get; set; }
            ///// <summary>
            ///// Country delegation id
            ///// </summary>
            //public int CountryDelegationId { get; set; }
            public string ErrorDetail { get; set; }
            public DateTime? CancelDate { get; set; }
            public string ExternalId { get; set; }
            public string MarketplaceId { get; set; }
            public DateTime? PublicationDate { get; set; }
        }
    }
}


using Infrastructure.Exceptions;
using System;
using static Infrastructure.InfrastructureConstants;

namespace Ald.Omega.Dispatcher.Domain
{

    public class CampaignGroupCountryDelegationData
    {
        public bool? CorrectSendCustomizationFile { get; private set; }

        /// <summary>
        /// Launch date of campaign
        /// </summary>
        public DateTime? LaunchDate { get; private set; }

        /// <summary>
        /// End of campaign
        /// </summary>
        public DateTime? DueDate { get; private set; }

        public CampaignGroupCountryDelegationData(bool? correctSendCustomizationFile, DateTime? launchDate, DateTime? dueDate)
        {
            CorrectSendCustomizationFile = correctSendCustomizationFile;
            LaunchDate = launchDate;
            DueDate = dueDate;
        }
    }


    /// <summary>
    /// Secondary marketplaces to publish the campaign
    /// </summary>
    public class CampaignGroupCountryDelegationSQL
    {
        /// <summary>
        /// Launch date of campaign
        /// </summary>
        public DateTime? LaunchDate { get; private set; }

        /// <summary>
        /// End of campaign
        /// </summary>
        public DateTime? DueDate { get; private set; }

        /// <summary>
        /// Status of the campaign secondary marketplace
        /// </summary>
        public string PublicationStatus { get; internal /*for testing */ set; }
        /// <summary>
        /// Date when the campaign secondary marketplace was published
        /// </summary>
        public DateTime? PublicationDate { get; internal /*for testing*/ set; }
        /// <summary>
        /// Date when the campaign was canceled in the marketplace
        /// </summary>
        public DateTime? CancelPublicationDate { get; internal /*for testing*/ set; }

        /// <summary>
        /// Publication errors
        /// </summary>
        public string PublicationErrorDetail { get; private set; }

        public bool? CorrectSendCustomizationFile { get; private set; }

        public string CustomizationPath { get; private set; }

        public DateTime? DeprecatedDate { get; private set; }
        /// <summary>
        /// External Id ASIN in amazon case
        /// </summary>		
        public string ExternalId { get; private set; }

        /// <summary>
        /// Country delegation of the campaign secondary marketplace
        /// </summary>		
        public virtual CountryDelegationSQL CountryDelegation { get; internal set; }

        /// <summary>
        /// True if the sold operation fails
        /// </summary>
        public bool SoldWithError { get; private set; }

        public virtual void CancelSoldWithError()
        {
            SoldWithError = false;
            PublicationErrorDetail = null;
        }

        internal void Revive()
        {
            if (PublicationStatus != CampaignMarketplaceStatus.PublishingError.ToString() &&
                PublicationStatus != CampaignMarketplaceStatus.Cancelled.ToString())
            {
                throw new InvalidOperationException($"Revive with the current status is not possible {PublicationStatus}");
            }
            Created();
        }

        public virtual CampaignGroupSQL CampaignGroup { get; private set; }

        internal CampaignGroupCountryDelegationSQL()
        {

        }

        public CampaignGroupCountryDelegationSQL(CountryDelegationSQL countryDelegation, CampaignGroupSQL campaignGroup, string publicationStatus, CampaignGroupCountryDelegationData data = null) : this()
        {
            CountryDelegation = countryDelegation;
            CampaignGroup = campaignGroup;
            PublicationStatus = publicationStatus;

            if (data != null)
            {
                CorrectSendCustomizationFile = data.CorrectSendCustomizationFile;
                LaunchDate = data.LaunchDate;
                DueDate = data.DueDate;
            }

        }

        public void Created()
        {
            PublicationStatus = CampaignMarketplaceStatus.Created.ToString();
            CancelPublicationDate = null;
            PublicationDate = null;
        }
        /// <summary>
        /// We set it manually when it fails
        /// </summary>
        /// <param name="externalId"></param>
        public void SetExternalId(string externalId)
        {
            ExternalId = externalId;
        }

        public void SetStatus(string publicationStatus, DateTime? publicationDate, string publicationErrorDetail, DateTime? cancelPublicationDate = null, bool withCancellationDate = false)
        {
            var mkNew = CampaignMarketplaceStatus.New(publicationStatus);
            switch (mkNew)
            {
                case CampaignMarketplaceStatus ms when ms == CampaignMarketplaceStatus.Created:
                case CampaignMarketplaceStatus ms2 when ms2 == CampaignMarketplaceStatus.Published:
                case CampaignMarketplaceStatus ms3 when ms3 == CampaignMarketplaceStatus.PublishingError:
                default:
                    PublicationDate = publicationDate;
                    PublicationErrorDetail = publicationErrorDetail;
                    PublicationStatus = publicationStatus;
                    if (withCancellationDate)
                        CancelPublicationDate = cancelPublicationDate;

                    break;
            }
        }

        public virtual void CorrectPublishingError()
        {
            if (this.PublicationStatus == CampaignMarketplaceStatus.Created.Description)
                return;

            if (this.PublicationStatus == CampaignMarketplaceStatus.PublishingError.Description)
                Created();
            else
                throw new StatusNotExpectedException(this.PublicationStatus);
        }

        public void SetPublicationStatusImages(string publicationStatus)
        {
            PublicationStatus = publicationStatus;

        }
        /// <summary>
        /// When the images processing is finished, we change the status from Waiting to Created
        /// </summary>
        public void FinishProcessingImages()
        {
            if (PublicationStatus == CampaignMarketplaceStatus.Waiting.Description)
                PublicationStatus = CampaignMarketplaceStatus.Created.Description;
            else
                throw new InvalidOperationException($"The status {CampaignMarketplaceStatus.Created.Description} can't be set from the status {PublicationStatus}");
        }
        public void Create(DateTime? launchDate)
        {
            if (launchDate.HasValue && launchDate.Value > DateTime.UtcNow)
                PublicationStatus = CampaignMarketplaceStatus.Waiting.ToString();
            else
                PublicationStatus = CampaignMarketplaceStatus.Created.ToString();
        }
        public void Cancel()
        {
            PublicationStatus = CampaignMarketplaceStatus.Cancelled.ToString();
            CancelPublicationDate = DateTime.UtcNow;
        }

        public void StartPublication(ActionStartPublication action)
        {
            bool modifyStatus = false;
            bool isModification = false;
            switch (action)
            {
				case ActionStartPublication.CampaignCreation:
                    modifyStatus = true;
                    isModification = false;
					break;
				case ActionStartPublication.UpdateCampaign:
					modifyStatus = true;
					isModification = true;
					break;
				case ActionStartPublication.CloseOperation:					
				case ActionStartPublication.Other:
				default:
					modifyStatus = false;
					break;
			}
            if(modifyStatus)
                PublicationStatus = isModification ? CampaignMarketplaceStatus.UpdatingCampaign.ToString() : CampaignMarketplaceStatus.PublishingPendingToProcess.ToString();
        }

        public void StartUpdateStock()
        {
            PublicationStatus = CampaignMarketplaceStatus.UpdatingStock.ToString();
        }

        public void StartCancellation()
        {
            PublicationStatus = CampaignMarketplaceStatus.CancellationRequested.ToString();
        }

        public void SetCustomizationPath(string customizationPath)
        {
            CorrectSendCustomizationFile = true;
            CustomizationPath = customizationPath;

        }
        /// <summary>
        /// Asign an existing one campaign group
        /// </summary>
        /// <param name="campaignGroup"></param>
        public void SetCampaignGroup(CampaignGroupSQL campaignGroup)
        {
            CampaignGroup = campaignGroup;

        }

        public void CancelError()
        {
            PublicationStatus = CampaignMarketplaceStatus.CancelError.ToString();
        }

        public void Published()
        {
            PublicationStatus = CampaignMarketplaceStatus.Published.ToString();

        }

        /// <summary>
        /// True if the sold operation fails
        /// </summary>
        /// <param name="publicationError"></param>
        public void SellWithError(string publicationError)
        {
            if (string.IsNullOrWhiteSpace(publicationError))
            {
                throw new ArgumentException($"'{nameof(publicationError)}' cannot be null or whitespace.", nameof(publicationError));
            }

            if (PublicationStatus != CampaignMarketplaceStatus.Published.ToString())
                throw new InvalidOperationException("Marketplace status should be Published");
            SoldWithError = true;
            PublicationErrorDetail = publicationError;
        }

        /// <summary>
        /// Set to false when sell operation is sent again again
        /// </summary>
        public void SellWithoutError()
        {
            if (PublicationStatus != CampaignMarketplaceStatus.Published.ToString())
                throw new InvalidOperationException("");
            SoldWithError = false;
        }

        public object Decrypt()
        {
            if (CountryDelegation != null)
                CountryDelegation.Decrypt();
            return this;
        }
    }
}
