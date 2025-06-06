protected internal virtual async Task<bool> ProcessCampaignImages(List<Image> listImages, List<ImageSQL> imagesSQL, List<ProcessImageResultModel> processImageResults, Campaign campaign)
{
    if (listImages == null || !listImages.Any())
        return false;

    if (imagesSQL == null || !imagesSQL.Any())
        return false;

    foreach (var image in listImages)
    {
        var result = _imageHelper.ProcessSingleImage(image, imagesSQL, _azureStorageConfig.Value, campaign.CampaignId, campaign.CountrySource, campaign.CountryDelegationId);
        processImageResults.Add(result);
    }

    return true;
}
