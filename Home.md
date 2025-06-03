public sealed class CampaignMarketplaceStatus
{
    /// <summary>
    /// Status code
    /// </summary>
    private readonly int _code;
    /// <summary>
    /// Status description
    /// </summary>
    private readonly string _description;

    /// <summary>
    /// Current code
    /// </summary>
    public int Code
    {
        get
        {
            return _code;
        }
    }
    /// <summary>
    /// Current description
    /// </summary>
    public string Description
    {
        get
        {
            return _description;
        }
    }
    /// <summary>
    /// Is Canceled  statuses
    /// </summary>
    public bool IsCanceled { get; set; }
    /// <summary>
    /// Is Active status
    /// </summary>
    public bool IsActive { get; set; }
    /// <summary>
    /// Is Final State -> Cancelled, Published, PublishedError
    /// </summary>
    public bool IsFinalState { get; set; }

    /// <summary>
    /// constructor
    /// </summary>
    /// <param name="code"></param>
    /// <param name="description"></param>
    /// <param name="isCanceled"></param>
    /// <param name="isActive"></param>
    /// <param name="isFinalState"></param>
    private CampaignMarketplaceStatus(int code, string description, bool isCanceled = false, bool isActive = false, bool isFinalState=false)
    {
        _code = code;
        _description = description;
        IsCanceled = isCanceled;
        IsActive = isActive;
        IsFinalState = isFinalState;
    }

    /// <summary>
    /// The images processing has ended
    /// </summary> 
    public static CampaignMarketplaceStatus Created = new CampaignMarketplaceStatus(2, "Created", isCanceled: false);
    /// <summary>
    /// The publication in the marketplace has started
    /// </summary>
    public static CampaignMarketplaceStatus PublishingPendingToProcess = new CampaignMarketplaceStatus(3, "PublishingPendingToProcess", isCanceled: false);
    /// <summary>
    /// Updating stock when the "parent campaign" is published. From "Pending Group" to "Updating Stock New Campaign"
    /// </summary>
    public static CampaignMarketplaceStatus UpdatingStockNewCampaign = new CampaignMarketplaceStatus(5, "UpdatingStockNewCampaign", isCanceled: false, isActive: true);
    /// <summary>
    ///  From Updating Stock New Campaign -> Published
    ///  From PublishingPendingToProcess -> Published
    /// </summary>
    public static CampaignMarketplaceStatus Published = new CampaignMarketplaceStatus(6, "Published", isCanceled: false, isActive: true, isFinalState : true);
    /// <summary>
    /// From Updating Stock New Campaign -> PublishingError
    /// From PublishingPendingToProcess -> PublishingError
    /// </summary>
    public static CampaignMarketplaceStatus PublishingError = new CampaignMarketplaceStatus(7, "PublishingError", isCanceled: false, isFinalState:true);
    /// <summary>
    /// CancellationRequested
    /// </summary>
    public static CampaignMarketplaceStatus CancellationRequested = new CampaignMarketplaceStatus(8, "CancellationRequested", isCanceled: true);            
    /// <summary>
    /// Campaign cancelled
    /// </summary>
    public static CampaignMarketplaceStatus Cancelled = new CampaignMarketplaceStatus(10, "Cancelled", isCanceled: true, isFinalState:true);
    /// <summary>
    /// Error in campaign cancellation
    /// </summary>
    public static CampaignMarketplaceStatus CancelError = new CampaignMarketplaceStatus(11, "CancelError", isCanceled: true);
    /// <summary>
    /// New order has be placed
    /// </summary>
    public static CampaignMarketplaceStatus UpdatingStock = new CampaignMarketplaceStatus(12, "UpdatingStock", isCanceled: false, isActive: true);
    /// <summary>
    /// Updating data of an existing campaign
    /// </summary>
    public static CampaignMarketplaceStatus UpdatingCampaign = new CampaignMarketplaceStatus(15, "UpdatingCampaign", isCanceled: false, isActive: true);
    /// <summary>
    /// Waiting for campaign validation before publishing to the marketplace
    /// </summary>
    public static CampaignMarketplaceStatus Waiting = new CampaignMarketplaceStatus(16, "Waiting", isCanceled: false, isActive: true);

    /// <summary>
    /// Campaign status by description
    /// </summary>
    /// <param name="description"></param>
    /// <returns></returns>            
    public static CampaignMarketplaceStatus New(string description)
    {
        switch (description)
        {
            case "Created":
            case "created":
                return Created;
            case "PublishingPendingToProcess":
            case "publishingPendingToProcess":
                return PublishingPendingToProcess;
            case "UpdatingStockNewCampaign":
            case "updatingStockNewCampaign":
                return UpdatingStockNewCampaign;
            case "Published":
            case "published":
                return Published;
            case "PublishingError":
            case "publishingError":
                return PublishingError;
            case "CancellationRequested":
            case "cancellationRequested":
                return CancellationRequested;
            case "Cancelled":
            case "cancelled":
                return Cancelled;
            case "CancelError":
            case "cancelError":
                return CancelError;
            case "UpdatingStock":
            case "updatingStock":
                return UpdatingStock;
            case "UpdatingCampaign":
            case "updatingCampaign":
                return UpdatingCampaign;
            case "Waiting":
            case "waiting":
                return Waiting;
            default:
                throw new NotImplementedException($"Description '{description}' is not implemented.");
        }
    }

    /// <summary>
    /// Campaign status by code
    /// </summary>
    /// <param name="code"></param>
    /// <returns></returns>            
    public static CampaignMarketplaceStatus New(int code)
    {
        switch (code)
        {
           case 2:
                return Created;
            case 3:
                return PublishingPendingToProcess;
            case 5:
                return UpdatingStockNewCampaign;
            case 6:
                return Published;
            case 7:
                return PublishingError;
            case 8:
                return CancellationRequested;             
            case 10:
                return Cancelled;
            case 11:
                return CancelError;
            case 12:
                return UpdatingStock;
            case 15:
                return UpdatingCampaign;
            case 16:
                return Waiting;
            default:
                throw new NotImplementedException();
        }
    }

    /// <summary>
    /// Description
    /// </summary>
    /// <returns></returns>
    public override string ToString()
    {
        return _description;
    }

}