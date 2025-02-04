Tengo esto en un test:

var campaignSQL = _fixture.Create<Domain.SimplyCampaignSQL>();

Y necesito configurarlo para que la propiedad IsPublished devuelva true.

Esta es la clase SimplyCampaignSQL:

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
    public required IEnumerable<SimplyCampaignGroupCountryDelegation> SimplyCampaignGroupCountryDelegations { get; init; }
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
                PublicationStatus == CampaignMarketplaceStatus.Cancelled.ToString();
            }
        }
        /// <summary>
        /// MarketplaceId to know status each one
        /// </summary>
		public string MarketplaceId { get; set; }
	}
}