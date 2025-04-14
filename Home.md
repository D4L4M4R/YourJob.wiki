        [Theory]
        public void GetErroredRequests_WithSpecificCriteria_ShouldReturnSpecifResults(int campaignId, string marketplaceId, string errorType, List<RequestDataReview> requestReviewed, string because)
        {

        }


    public class RequestDataReview
    {
        public RequestSQL Request { get; set; }
        public CampaignGroupCountryDelegationSQL CampaignGroupCountryDelegation { get; set; }
    }