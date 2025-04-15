![image](https://github.com/user-attachments/assets/ad934da1-ac4b-4dac-800d-bcc76e1441c1)

    public class CampaignErroredRequestData
    {
        public int Id { get; set; }
        public string marketplaceId { get; set; }
        public string Error { get; set; }
    }

List<CampaignErroredRequestData> erroredRequestRetry

GetErroredRequests(List<int> campaignsId, string marketplaceId, string errorType)