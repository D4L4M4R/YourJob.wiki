Si a esto:

var request = fixture.Build<RequestSQL>()
    .With(r => r.Id, 1)
    .Create();

Le quito el:
.With(r => r.Id, 1)

Me da NotImplementedException aquí:

        public static RequestTypeEnum New(int code)
        {
            switch (code)
            {
                case 1: return SubmitCampaign;
                case 2: return ChangeOrderStatus;
                case 3: return ChangeCampaignStatus;
                case 4: return CancelOrder;
                case 6: return ModifyCampaign;
                case 10: return OrderAdjustments;
                case 11: return DeleteGroup;
                case 12: return SubmitCampaignOffer;
                case 13: return SubmitCancelCampaignOffer;
                case 20: return ChangePrice;
                case 21: return CampaignReactivation;
                case 26: return UpdateDates;
                case 30: return ChangeStockIncrease;
                case 31: return ChangeStockDecrease;
                case 32: return ChangeStockCancelOrder;
                case 33: return ChangeStockNewOrder;
                case 34: return CancelCampaign;
                case 24: return UpdateImages;
                case 35: return CampaignCloseOperation;
                case 36: return ChangeStockNewReservation;
                case 37: return ChangeStockCancelReservation;
                default: throw new NotImplementedException();
            }
        }

Esta es la clase completa:

public class RequestTypeEnum
{
    /// <summary>
    /// To submit new campaigns
    /// </summary>
    public static RequestTypeEnum SubmitCampaign = new RequestTypeEnum("SubmitCampaign", 1);
    /// <summary>
    /// To change order status
    /// </summary>
    public static RequestTypeEnum ChangeOrderStatus = new RequestTypeEnum("ChangeOrderStatus", 2);
    /// <summary>
    /// To change Campaign Status request
    /// </summary>
    public static RequestTypeEnum ChangeCampaignStatus = new RequestTypeEnum("ChangeCampaignStatus", 3);
    /// <summary>
    /// Cancel Order request
    /// </summary>
    public static RequestTypeEnum CancelOrder = new RequestTypeEnum("CancelOrder", 4);
    /// <summary>
    /// To modify campaigns
    /// </summary>
    public static RequestTypeEnum ModifyCampaign = new RequestTypeEnum("ModifyCampaign", 6);
    ///// <summary>
    ///// When a new campaign is over an existing group
    ///// When a campaign is canceled
    ///// </summary>
    //ChangeStockPrice  = new RequestTypeEnum("",  7,		
    /// <summary>
    /// When we do an order adjustments
    /// </summary>
    public static RequestTypeEnum OrderAdjustments = new RequestTypeEnum("OrderAdjustments", 10);
    /// <summary>
    /// When we do a request of delete group 10/11
    /// </summary>
    public static RequestTypeEnum DeleteGroup = new RequestTypeEnum("DeleteGroup", 11);
    /// <summary>
    /// Request to submit campaign offer.
    /// </summary>
    public static RequestTypeEnum SubmitCampaignOffer = new RequestTypeEnum("SubmitCampaignOffer", 12);
    /// <summary>
    /// Request to cancel campaign offer.
    /// </summary>
    public static RequestTypeEnum SubmitCancelCampaignOffer = new RequestTypeEnum("SubmitCancelCampaignOffer", 13);
    /// <summary>
    /// Request to change campaign base price.
    /// </summary>
    public static RequestTypeEnum ChangePrice = new RequestTypeEnum("ChangePrice", 20);
    /// <summary>
    /// Campaign Reactivation
    /// </summary>
    public static RequestTypeEnum CampaignReactivation = new RequestTypeEnum("CampaignReactivation", 21);
    /// <summary>
    /// Request to submit images to Carmarketplace
    /// </summary>
    public static RequestTypeEnum UpdateImages = new RequestTypeEnum("UpdateImages", 24);
    /// <summary>
    /// Update campaign dates
    /// </summary>
    public static RequestTypeEnum UpdateDates = new RequestTypeEnum("UpdateDates", 26);
    /// <summary>
    /// Change stock increse op
    /// </summary>
    public static RequestTypeEnum ChangeStockIncrease = new RequestTypeEnum("ChangeStockIncrease", 30);
    /// <summary>
    ///Change stock decrease op
    /// </summary>
    public static RequestTypeEnum ChangeStockDecrease = new RequestTypeEnum("ChangeStockDecrease", 31);
    /// <summary>
    /// Change stock cancel order
    /// </summary>
    public static RequestTypeEnum ChangeStockCancelOrder = new RequestTypeEnum("ChangeStockCancelOrder", 32);
    /// <summary>
    /// ChangeStockNewOrder
    /// </summary>
    public static RequestTypeEnum ChangeStockNewOrder = new RequestTypeEnum("ChangeStockNewOrder", 33);
    /// <summary>
    /// Cancel Campaign
    /// </summary>
    public static RequestTypeEnum CancelCampaign = new RequestTypeEnum("CancelCampaign", 34);
    /// <summary>
    /// Campaign close operation
    /// </summary>
    public static RequestTypeEnum CampaignCloseOperation = new RequestTypeEnum("CampaignCloseOperation", 35);
    /// <summary>
    /// Change stock new reservation
    /// </summary>
    public static RequestTypeEnum ChangeStockNewReservation = new RequestTypeEnum("ChangeStockNewReservation", 36, true);
    /// <summary>
    /// Change stock cancel reservation
    /// </summary>
    public static RequestTypeEnum ChangeStockCancelReservation = new RequestTypeEnum("ChangeStockCancelReservation", 37, true);
    

    /// <summary>
    /// Description of the entity
    /// </summary>
    public string Description { get; set; }
    /// <summary>
    /// Code of the entity
    /// </summary>
    public int Code { get; set; }
    // Should get reservation id
    [NotMapped]
    public bool GetReservationId { get; set; }
    protected RequestTypeEnum()
    {
    }
    private RequestTypeEnum(string description, int code, bool getReservationId = false) : this()
    {
        Description = description;
        Code = code;
        GetReservationId = getReservationId;
    }
    /// <summary>
    /// To create new EntityTypeEnum
    /// </summary>
    /// <param name="code"></param>
    /// <returns></returns>
    public static RequestTypeEnum New(int code)
    {
        switch (code)
        {
            case 1: return SubmitCampaign;
            case 2: return ChangeOrderStatus;
            case 3: return ChangeCampaignStatus;
            case 4: return CancelOrder;
            case 6: return ModifyCampaign;
            case 10: return OrderAdjustments;
            case 11: return DeleteGroup;
            case 12: return SubmitCampaignOffer;
            case 13: return SubmitCancelCampaignOffer;
            case 20: return ChangePrice;
            case 21: return CampaignReactivation;
            case 26: return UpdateDates;
            case 30: return ChangeStockIncrease;
            case 31: return ChangeStockDecrease;
            case 32: return ChangeStockCancelOrder;
            case 33: return ChangeStockNewOrder;
            case 34: return CancelCampaign;
            case 24: return UpdateImages;
            case 35: return CampaignCloseOperation;
            case 36: return ChangeStockNewReservation;
            case 37: return ChangeStockCancelReservation;
            default: throw new NotImplementedException();
        }
    }
    public override string ToString()
    {
        return Description;
    }
    public override bool Equals(object obj)
    {
        if (!(obj is RequestTypeEnum other))
            return false;

        if (ReferenceEquals(this, other))
            return true;

        if (GetRealType() != other.GetRealType())
            return false;

        if (Code == 0 || other.Code == 0)
            return false;

        return Code == other.Code;
    }

    public static bool operator ==(RequestTypeEnum a, RequestTypeEnum b)
    {
        if (a is null && b is null)
            return true;

        if (a is null || b is null)
            return false;

        return a.Equals(b);
    }

    public static bool operator !=(RequestTypeEnum a, RequestTypeEnum b)
    {
        return !(a == b);
    }

    public override int GetHashCode()
    {
        return (GetRealType().ToString() + Code).GetHashCode();
    }

    private Type GetRealType()
    {
        Type type = GetType();

        if (type.ToString().Contains("Castle.Proxies."))
            return type.BaseType;

        return type;
    }
}   


Y luego están esta:

public class CampaignGroupSQL : BaseEntitySQL
{
    /// <summary>
	/// Id of the entity
	/// </summary>
    [Key]
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public new int Id 
    { 
        get;
        internal set;
    }
    /// <summary>
    /// Car
    /// </summary>		
    public CarSQL Car { get; internal set; }

    /// <summary>
    /// Plate number
    /// </summary>
    public string PlateNumber { get; internal set; }

    /// <summary>
    /// Car is in used condition
    /// </summary>
    public bool UsedCar { get; internal set; }

    /// <summary>
    /// When a campaign has a related close operation, this will be 'true'
    /// </summary>
    public bool Sold { get; internal set; }

    /// <summary>
    /// CountryCampaignId of the campaign that generated the group
    /// </summary>
    public string SKU { get; internal set; }

    /// <summary>
    /// Category of the cars included into the campaign
    /// </summary>
    public string Category { get; internal set; }


    /// <summary>
    /// Campaigns
    /// </summary>
    public IEnumerable<CampaignSQL> Campaigns { get; internal set; }
    /// <summary>
    /// SubmissionCampaignGroup FK
    /// </summary>
    public List<SubmissionCampaignGroupSQL> SubmissionCampaignGroup { get; internal set; }


    private readonly List<PricingGroupSQL> _pricingGroups;
    /// <summary>
    /// PricingGroups FK
    /// </summary>
    public IReadOnlyCollection<PricingGroupSQL> PricingGroups  => _pricingGroups;

    /// <summary>
    /// Groups
    /// </summary>
    /// 
    public List<CampaignGroupCountryDelegationSQL> _campaignGroupCountryDelegation;

    public virtual IReadOnlyCollection<CampaignGroupCountryDelegationSQL> CampaignGroupCountryDelegation => _campaignGroupCountryDelegation;


    /// <summary>
    /// Default constructor
    /// </summary>
    internal protected CampaignGroupSQL()
    {
        _pricingGroups = new List<PricingGroupSQL>();            
    }

    public CampaignGroupSQL(CarSQL car, string plateNumber,bool usedCar, bool sold, string sku, string category):this()
    {
        Car = car ?? throw new ArgumentNullException(nameof(car));
        PlateNumber = plateNumber;
        UsedCar = usedCar;
        Sold = sold;
        SKU = sku;
        Category = category;
    }

    /// <summary>
    /// Add a new pricing group to the existing ones
    /// </summary>
    /// <param name="pricingGroupSQL"></param>
    public void AddPricingGroup(PricingGroupSQL pricingGroupSQL)
    {
        if (pricingGroupSQL is null)
        {
            throw new ArgumentNullException(nameof(pricingGroupSQL));
        }

        List<PricingGroupSQL> allPrices = new List<PricingGroupSQL>();
        allPrices.Add(pricingGroupSQL);
        allPrices.AddRange(_pricingGroups);            

        ValidatePricings(allPrices);

        var instance = new PricingGroupSQL(pricingGroupSQL.PricingId, pricingGroupSQL.YearKms, pricingGroupSQL.TermInMonths, pricingGroupSQL.MonthFee, pricingGroupSQL.DownPayment, pricingGroupSQL.FinanceMode ?? FinanceModes.leasing, pricingGroupSQL.AnnualMileageUnit, pricingGroupSQL.UrlImage);

        _pricingGroups.Add(instance);
    }

    /// <summary>
    /// Remove all and all of them
    /// </summary>
    /// <param name="pricingsGroups"></param>
    /// <param name="financeMode"></param>
    public void SetPricingGroups(IEnumerable<PricingGroupSQL> pricingsGroups)
    {
        IEnumerable<PricingGroupSQL> instances = null;
        ValidatePricings(pricingsGroups);
        if (pricingsGroups?.Any() ?? false)
        {
            // first create instances to avoid partial state update
            instances = pricingsGroups.Select(t => new PricingGroupSQL(t.PricingId, t.YearKms, t.TermInMonths, t.MonthFee, t.DownPayment, t.FinanceMode ?? FinanceModes.leasing, t.AnnualMileageUnit, t.UrlImage));
        }
        _pricingGroups.Clear();
        if (instances?.Any() ?? false)
        {
            _pricingGroups.AddRange(instances);
        }
    }
    /// <summary>
    /// Remove only of the current type
    /// </summary>
    /// <param name="pricingsGroups"></param>
    /// <param name="financeMode"></param>
    public void SetPricingGroups(IEnumerable<PricingGroupSQL> pricingsGroups, FinanceModes financeMode)
    {
        IEnumerable<PricingGroupSQL> instances = null;
        ValidatePricings(pricingsGroups);
        if (pricingsGroups?.Any() ?? false)
        {
            // first create instances to avoid partial state update
            instances = pricingsGroups.Select(t => new PricingGroupSQL(t.PricingId, t.YearKms, t.TermInMonths, t.MonthFee, t.DownPayment, financeMode, t.AnnualMileageUnit, t.UrlImage));
        }
        _pricingGroups.RemoveAll(p => p.FinanceMode == financeMode);
        if (instances?.Any() ?? false)
        {
            _pricingGroups.AddRange(instances);
        }
    }

	private void ValidatePricings(IEnumerable<PricingGroupSQL> pricingsGroups)
    {
        // Validate no duplicated PricingId
        var duplicatedId = DuplicatedPricingIds(pricingsGroups);
        if (!string.IsNullOrEmpty(duplicatedId))
        {
            throw new InvalidOperationException($"The pricingId '{duplicatedId}' is duplicated.");
        }

        // Validate terms and conditions duplicated
        var duplicatedConditions = ValidateTermsAndConditions(pricingsGroups);
        if (!string.IsNullOrEmpty(duplicatedConditions))
        {
            throw new InvalidOperationException($"The pricing conditions ({duplicatedConditions}) are duplicated.");
        }
    }

    /// <summary>
    /// Validate no duplicated PricingId
    /// </summary>
    /// <returns></returns>
    private string DuplicatedPricingIds(IEnumerable<PricingGroupSQL> pricingsGroups)
    {
        if (!(pricingsGroups?.Any() ?? false))
        {
            return null;
        }

        var groups = pricingsGroups.GroupBy(p => p.PricingId).ToList();
        foreach (var g in groups)
        {
            if (g.Count() > 1)
            {
                return g.Key;
            }
        }
        return null;
    }

    /// <summary>
    /// Validate terms and conditions duplicated
    /// </summary>
    /// <param name="pricingsGroups"></param>
    /// <returns></returns>
    private string ValidateTermsAndConditions(IEnumerable<PricingGroupSQL> pricingsGroups)
    {
        if (!(pricingsGroups?.Any() ??  false))
        {
            return null;
        }
        
        var groups = pricingsGroups.Where(p => p.TermInMonths.HasValue && p.YearKms.HasValue && p.FinanceMode == FinanceModes.leasing)
            .GroupBy(p => new { TermInMonths = p.TermInMonths, YearKms = p.YearKms, DownPayment = p.DownPayment??0})
            .ToList();

        foreach (var g in groups)
        {
            if (g.Count() > 1)
            {                    
                return string.Format("The pricing conditions ({0},{1},{2}) are duplicated.", g.Key.TermInMonths, g.Key.YearKms, g.Key.DownPayment);
            }
        }
        return null;
    }

    public void SetCategory(string category)
    {
        Category = category;
    }

    public void SetPlateNumber(string plateNumber)
    {
        PlateNumber = plateNumber;
    }
    /// <summary>
    /// Change the current car of the campaign group
    /// </summary>
    /// <param name="car"></param>
    public void ChangeCar(CarSQL car)
    {
        Car = car;
    }

    public void RemovePricings()
    {
        _pricingGroups.Clear();
    }
    /// <summary>
    /// Group STock
    /// </summary>
    [NotMapped]
    public int CampaignGroupStock
    {
        get
        {
            return CalculateStockCampaings();
        }
    }
    [NotMapped]
    public double CampaignGroupPrice
    {
        get
        {
            if (PricingGroups != null && PricingGroups.Count() > 0)
            {
                return PricingGroups.Min(p => p.MonthFee);
            }
            return 0;
        }
    }


    /// <summary>
    /// Calculates the Stock of the active campaigns of the group
    /// </summary>
    /// <returns></returns>
    private int CalculateStockCampaings()
    {
        if (Campaigns != null)
        {
            List<CampaignSQL> activeCampaigns = new List<CampaignSQL>();

            try
            {
                activeCampaigns = ActiveCampaigns(DateTime.Today.Date);
            }
            catch
            {
                throw;
            }

            return activeCampaigns.Count() > 0 ? activeCampaigns.Sum(x => (x.StockCampaign?.StockQuantity) ?? 0) : 0;
        }
        else
            return 0;
    }
    /// <summary>
    /// We take the campaign with status "Created" to assign the order. Others should be in "Deleted". New feature
    /// </summary>
    /// <param name="date"></param>
    /// <returns></returns>
    private List<CampaignSQL> ActiveCampaigns(DateTime date)
    {
        if (Campaigns == null)
        {
            throw new Exception("Campaigns field is null");
        }
        var dateForDueDate = date.AddDays(-1);
        var c = Campaigns.Where(x =>
              ((x.LaunchDate.HasValue && x.LaunchDate.Value.Date <= date) || !x.LaunchDate.HasValue)
           && x.Draft == false
           && ((x.DueDate.HasValue && x.DueDate.Value.Date >= dateForDueDate) || !x.DueDate.HasValue)
           && x.ValidationStatus == CampaignStatus.Created.ToString());

        return c.ToList();
    }
    /// <summary>
    /// Get the campaign by order date 
    /// Active Campaigns with stock and DueDate first to finish
    /// </summary>
    /// <param name="orderDate"></param>
    /// <param name="firstCampaign">Indicate if the campaign of the order is found or gets the first one</param>
    /// <returns></returns>
    public CampaignSQL GetCampaignIdForOrder(DateTime orderDate, out bool firstCampaign)
    {
        CampaignSQL campaign = null;
        firstCampaign = false;

        if (Campaigns?.Count() > 0)
        {
            var campaigntmp = ActiveCampaigns(orderDate);
            if (campaigntmp?.Count > 0)
            {
                campaign = campaigntmp.Where(x => x.StockCampaign.StockQuantity > 0).OrderBy(x => x.DueDate).FirstOrDefault();
            }
            if (campaign == null)
            {
                campaign = Campaigns.FirstOrDefault();
                if(campaign!=null)
                    firstCampaign = true;
            }
        }

        return campaign;
    }

    public void AddCountryDelegation(CountryDelegationSQL countryDelegation, string status, CampaignGroupCountryDelegationData data = null)
    {            

        if (_campaignGroupCountryDelegation == null)
            _campaignGroupCountryDelegation = new List<CampaignGroupCountryDelegationSQL>();

        var existingCD = _campaignGroupCountryDelegation.FirstOrDefault(p => p.CountryDelegation.Id == countryDelegation.Id);
        if (existingCD != null)
        {
            existingCD.Revive();
        }
        else
        {
            var instance = new CampaignGroupCountryDelegationSQL(countryDelegation, this, status, data);
            _campaignGroupCountryDelegation.Add(instance);
        }
    }

    public void UpdateData(string sKU, string category, bool sold, string plateNumber, bool usedCar)
    {
        SKU = sKU;
        Category = category;
        //To avoid set Sold by error ¿?
        //Sold = sold;
        PlateNumber = plateNumber;
        UsedCar = usedCar;
    }

    public void SetCar(CarSQL existingCarInParent)
    {
        Car = existingCarInParent;
    }

    public void Sell()
    {
        Sold = true;
    }

    public void UnSell()
    {
        Sold = false;
    }

    /// <summary>
    /// Send sell operation after failure
    /// </summary>
    /// <param name="countryDelegationId"></param>
    /// <param name="errorDetail"></param>
    public void SetSoldWithError(int countryDelegationId, string errorDetail)
    {
        var cgcd = _campaignGroupCountryDelegation.Single(p => p.CountryDelegation.Id == countryDelegationId);
        if (Sold)
        {
            cgcd.SellWithError(errorDetail);
        }
        else
        {
            throw new InvalidOperationException($"To send sold with error the campaign group should be sold");
        }
    }
}

Y esta:

public class CountryDelegationSQL : BaseEntitySQL, IEncryptationOnlyDecrypt
{
	public class CountryDelegationEmailData
	{
		public CountryDelegationEmailData(string mailFrom, string mailApiKey, string apiSecret, string countryContact)
		{
			MailFrom = mailFrom;
			MailApiKey = mailApiKey;
			ApiSecret = apiSecret;
			CountryContact = countryContact;				
		}

		/// <summary>
		/// Mail from we sent the email
		/// </summary>
		public string MailFrom { get; internal set; }
		/// <summary>
		/// Mailjet Api Key
		/// </summary>
		public string MailApiKey { get; internal set; }

		/// <summary>
		/// Mailjet API secret
		/// </summary>
		public string ApiSecret { get; internal set; }

		/// <summary>
		/// People of contact of the country
		/// </summary>
		public string CountryContact { get; internal set; }
	
	}

	public static readonly CountryDelegationSQL Spain = new(null, new MarketplaceDelegationSQL("AMZ", "http://localhost/test", "AMZ", "-"));
   

    internal CountryDelegationSQL()
    {
		
	}

	public CountryDelegationSQL(OwnerSQL owner, MarketplaceDelegationSQL marketplace, string aWSAccessKeyId = "", string secretKey = "", string mWSAuthToken = "", string sellerId = "",string amzPayAWSAccessKeyId = "", string amzPaySecretKey = "", string amzPaySellerId = "", string amzPayClientId = "",  bool sendParentToo = true, bool active = true, CountryDelegationEmailSQL countryDelegationEmail = null, bool canAcceptDenied = false, bool readOrders = false, string countryMarketplaceId = "")
	{
		Owner = owner;
		MarketplaceDelegation = marketplace;
		AWSAccessKeyId = aWSAccessKeyId;
		SecretKey = secretKey;
		MWSAuthToken = mWSAuthToken;
		SellerId = sellerId;
		AmzPayAWSAccessKeyId = amzPayAWSAccessKeyId;
		AmzPaySecretKey = amzPaySecretKey;
		AmzPaySellerId = amzPaySellerId;
		AmzPayClientId = amzPayClientId;
		SendParentToo = sendParentToo;
		Active = active;
		CountryDelegationEmail = countryDelegationEmail;
		CanAcceptDenied = canAcceptDenied;
		ReadOrders = readOrders;
		CountryMarketplaceId = countryMarketplaceId;
	}		

    public void SetCountryDelegationEmail(CountryDelegationEmailData countryDelegationEmail)
	{
		CountryDelegationEmail = (CountryDelegationEmailSQL)new CountryDelegationEmailSQL(countryDelegationEmail.MailFrom, countryDelegationEmail.MailApiKey, countryDelegationEmail.ApiSecret, countryDelegationEmail.CountryContact);			
	}

	public void SetTemplates(List<EmailTemplateConfigSQL> templates)
	{
		CountryDelegationEmail.SetEmailTemplates(templates);
	}

	public void AddDefaultTemplateData(OwnerSQL owner)
	{
		if (CountryDelegationEmail == null)
		{
			throw new NullReferenceException("The default Email Delegation can't be null");
		}

		var templates = new List<EmailTemplateConfigSQL>();
		if (owner.SubCountries != null)
		{
			foreach (var country in owner.SubCountries)
			{
				templates.Add(new EmailTemplateConfigSQL(country, "Confirm Template", 1338130, EmailTypeEnum.ConfirmOrder.Code));
				templates.Add(new EmailTemplateConfigSQL(country, "Remind Template", 1338170, EmailTypeEnum.ReminderOrder.Code));
				templates.Add(new EmailTemplateConfigSQL(country, "Cancel Order Template", 1338195, EmailTypeEnum.CancelOrder.Code));
				templates.Add(new EmailTemplateConfigSQL(country, "Request Error Template", 602800, EmailTypeEnum.RequestError.Code, toMail: "ruben.garrido-servicioext@aldautomotive.com", toName: "Ruben Garrido"));
			}
			CountryDelegationEmail.SetEmailTemplates(templates);
		}
	}


	/// <summary>
	/// AWSAccessKeyId
	/// </summary>		
	public string AWSAccessKeyId { get; internal set; }
	
	/// <summary>
	/// Secret key to conect AMZ
	/// </summary>		
	public string SecretKey { get; internal set; }
	

	/// <summary>
	/// MWSAuthToken to connect to AMZ
	/// </summary>		
	public string MWSAuthToken { get; internal set; }

	
	/// <summary>
	/// Seller Id of AMZ
	/// </summary>		
	public string SellerId { get; internal set; }
	
	/// <summary>
	/// Amz Pay AWS access key
	/// </summary>		
	public string AmzPayAWSAccessKeyId { get; internal set; }
	
	/// <summary>
	/// AMZ pay secret
	/// </summary>		
	public string AmzPaySecretKey { get; internal set; }
	
	/// <summary>
	/// Amz Pay Seller Id
	/// </summary>		
	public string AmzPaySellerId { get; internal set; }
	
	/// <summary>
	/// Amazon client Id
	/// </summary>		
	public string AmzPayClientId { get; internal set; }		
	/// <summary>
	/// If Country Delegation is Active
	/// </summary>
	public bool Active { get; set; }
	/// <summary>
	/// Last time we read an order for this country delegation
	/// </summary>
	public DateTime LastTimeOrderRead { get; set; }
	/// <summary>
	/// Indicates if the orders should be read from the marketplace
	/// </summary>
	public bool ReadOrders { get; set; }
	/// <summary>
	/// Auth token
	/// </summary>
	[NotMapped]
	public string AuthToken { get; set; }

	/// <summary>
	/// Send Parent Too
	/// </summary>		
	public bool SendParentToo { get; internal set; }

    /// <summary>
    /// Country Marketplace Id
    /// </summary>
    	public string CountryMarketplaceId { get; set; }		

	/// <summary>
	/// Decrypt sensible data
	/// Alloy patch order status from 'Denied' to 'Accepted'
	/// </summary>
	public bool CanAcceptDenied { get; set; }		

	/// <summary>
	/// Entity Country FK
	/// </summary>
	public virtual OwnerSQL Owner { get; internal set; }

	/// <summary>
	/// Marketplace Delegation FK
	/// </summary>
	public virtual MarketplaceDelegationSQL MarketplaceDelegation { get; internal /*for testing*/ set; }

	/// <summary>
	/// Country delegation Email FK
	/// </summary>		
	public virtual CountryDelegationEmailSQL CountryDelegationEmail { get; private set; }

	private bool _decrypted;
	public bool Decrypted => _decrypted;

	public bool SendRequest { get; internal set; }

    private readonly List<CampaignGroupCountryDelegationSQL> _campaignGroupCountryDelegations = null;
    /// <summary>
    /// CampaignGroupCountryDelegationSQL FK
    /// </summary>
    public IReadOnlyCollection<CampaignGroupCountryDelegationSQL> CampaignGroupCountryDelegations => _campaignGroupCountryDelegations;

    /// <summary>
    /// Decrypt sensible data 
    /// </summary>
    /// <returns></returns>
    public object Decrypt()
	{
		if (!_decrypted)
		{
			this.AWSAccessKeyId = Encrypter.Decrytp(AWSAccessKeyId);
			this.SecretKey = Encrypter.Decrytp(SecretKey);
			this.SellerId = Encrypter.Decrytp(SellerId);
			this.MWSAuthToken = Encrypter.Decrytp(MWSAuthToken);
			this.AmzPayAWSAccessKeyId = Encrypter.Decrytp(AmzPayAWSAccessKeyId);
			this.AmzPaySecretKey = Encrypter.Decrytp(AmzPaySecretKey);
			this.AmzPaySellerId = Encrypter.Decrytp(AmzPaySellerId);
			this.AmzPayClientId = Encrypter.Decrytp(AmzPayClientId);
			if (MarketplaceDelegation != null)
			{
				MarketplaceDelegation = MarketplaceDelegation.Decrypt() as MarketplaceDelegationSQL;

			}
			_decrypted = true;
		}
		return this;
	}
	
	public void RemoveCountryDelegationEmail()
	{
		if (CountryDelegationEmail != null)
		{
			RemoveEmailTemplates();
		}

		CountryDelegationEmail = null;
	}

	internal void RemoveEmailTemplates()
	{
		CountryDelegationEmail.DeleteTemplates();
	}		
}