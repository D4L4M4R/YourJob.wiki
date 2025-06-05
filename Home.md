protected internal virtual async Task<(bool, string)> UpdateCampaignsImagesOK(Campaign campaign, CampaignImagesData campaignImagesData, List<Image> imageList, string campaignId)
{
	string errorMessage = string.Empty;

	var previousStatus = campaignImagesData.ValidationStatus;
	var newStatusCampaign = CampaignStatus.Created.ToString();

	//Set campaign validation status
	campaignImagesData.SetValidationStatus(CampaignStatus.Created);

	var campaignGroupCountryDelegations = campaignImagesData.CampaignGroupCountryDelegations.Where(x => x.PublicationStatus == CampaignMarketplaceStatus.Waiting.ToString());
	foreach (var campaignGroupCountryDelegation in campaignGroupCountryDelegations)
	{
		campaignGroupCountryDelegation.Create(campaignImagesData.LaunchDate);
	} 
	var batchUpdate = new List<int>();
	try
	{
		_campaignRepository.UpdateCampaignCreatedFromProcessingImages(campaignImagesData, statusFrom: previousStatus, batchUpdate: out batchUpdate);
	}
	catch (Exception ex)
	{
		_plasmaLogger.WriteLog(campaignId, LogCodes.Error, errorDescription: $"Campaign update problem after process images {campaign.Id} in SQL: {ex.Message}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
		errorMessage = ex.Message;
		return (false, errorMessage);
	}

	//If an error occurs updating cosmos, after processing ok images and updating sql, we considerer the process ok
	campaign.CampaignStatus = CampaignStatus.Created.Code;
	try
	{
		var campaignUpdated = await _campaignCosmosServices.UpdateCampaign(campaign, campaign.CountryDelegationId.ToString());
	}
	catch (Exception ex)
	{
		_plasmaLogger.WriteLog(campaignId, LogCodes.Error, errorDescription: $"Error updating campaign {campaign.Id} in cosmos after process it ok", exceptionMessage: ex.Message);
	}

	try
	{
		if (batchUpdate.Any())
		{					

			var batchs = (_batchRepository.GetByListId(batchUpdate)).ToList();
			if (batchs?.Any() ?? false)
			{
				var countryDelegationId = _countryDelegationRepository.GetCountryDelegationIdByOwnerMarketplaceId(campaignImagesData.OwnerId,MarketplaceEnum.ALDFlex.MarketplaceId);
				if (!countryDelegationId.HasValue)
				{
					_plasmaLogger.WriteLog($"Process Images: No country delegation id to send sb batch message", LogCodes.Warning, string.Empty, errorDescription: $"Process Images: No country delegation id to send sb batch message CampaignId:{campaignImagesData.Id} - BatchId:{batchs.FirstOrDefault().Id}");
				}
				else
				{

					foreach (var batch in batchs)
					{
						await SendBatchBus(batch, countryDelegationId.Value);
					}
				}
			}
		}
	}
	catch (Exception ex)
	{
		_plasmaLogger.WriteLog(campaignId, LogCodes.Error, errorDescription: $"Error sending batchs to service bus: {ex.Message}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
		throw;
	}

	return (true, errorMessage);
}