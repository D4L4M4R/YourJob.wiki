        private void ValidateErroredRequest(List<CampaignErroredRequestData> erroredRequestRetry)
        {
            if (erroredRequestRetry == null || !erroredRequestRetry.Any())
                throw new ArgumentException($"'{nameof(erroredRequestRetry)}' cannot be null or empty.", nameof(erroredRequestRetry));

            var invalidErrors = erroredRequestRetry
                .Where(x => !Enum.TryParse<RequestErrorTypeEnum>(x.Error, ignoreCase: false, out _))
                .ToList();

            if (invalidErrors.Any())
            {
                var invalidValues = string.Join(", ", invalidErrors.Select(x => x.Error));
                throw new ArgumentException($"The following errors are not valid: {invalidValues}");
            }

            var invalidIds = erroredRequestRetry.Where(x => x.Id <= 0).ToList();
            if (invalidIds.Any())
            {
                throw new ArgumentException("There are invalid Ids.");
            }

            var invalidMarketplaces = erroredRequestRetry.Where(x => string.IsNullOrWhiteSpace(x.MarketplaceId)).ToList();
            if (invalidMarketplaces.Any())
            {
                throw new ArgumentException("There are invalid marketplaceId.");
            }
        }

    [Serializable]
    public class CampaignsErroredSolvingCommand
    {
        public List<CampaignErroredRequestData> ErroredRequestData { get; }
        public string CountryCode { get; }

        public CampaignsErroredSolvingCommand(List<CampaignErroredRequestData> erroredRequestData, string countryCode)
        {
            ErroredRequestData = erroredRequestData;
            CountryCode = countryCode;
        }
    }

    public class CampaignErroredRequestData
    {
        public int Id { get; set; }
        public string MarketplaceId { get; set; }
        public string Error { get; set; }
    }