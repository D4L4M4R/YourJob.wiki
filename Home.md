    [Serializable]
    public class CampaignsErroredQueryCommand
    {
        public int? PageSize { get; private set; }
        public int? PageNumber { get; private set; }
        public string CountryCode { get; }
        public string CampaignStatus { get; }

        public CampaignsErroredQueryCommand(int? pageSize = 10, int? pageNumber = 1, string countryCode = "", string campaignStatus = null)
        {
            PageSize = pageSize;
            PageNumber = pageNumber;
            CountryCode = countryCode;
            CampaignStatus = campaignStatus;
        }
    }