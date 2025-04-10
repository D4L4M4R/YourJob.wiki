var validErrorStatuses = new[]
{
    CampaignStatusEnum.CancelError.ToString(),
    CampaignStatusEnum.PublishingError.ToString(),
    "SoldWithError"
};

if (!string.IsNullOrWhiteSpace(campaignStatus) &&
    !validErrorStatuses.Contains(campaignStatus, StringComparer.OrdinalIgnoreCase))
{
    throw new ArgumentException($"El estado '{campaignStatus}' no es válido.");
}
