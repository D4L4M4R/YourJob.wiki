Pasamos al método FillObjectsProcessResultFeed. Lo he cambiado a internal protected virtual, con lo que quedaría así:

internal protected virtual void FillObjectsProcessResultFeed(SubmissionResult submissionResult, out CampaignMarketplaceStatus newStatus, ref FeedStatus newFeedStatus, out CampaignMessage busCampaign, out int campaignPublishedOK, out string errorDetail, List<MarketplaceResultLine> campaignErrors, List<MarketplaceResultLine> campaignWarnings, CampaignGroupSubmission.CampaignSubmission campaignSubmission, CampaignGroupSubmission campaignGroupSubmission)
{
	string marketplaceId;
    campaignPublishedOK = 0;
	StringBuilder errorBuilder = new StringBuilder();
	CampaignActions buscampaignsAction = CampaignActions.PublishCampaignMarketplace;
    var campaignGroupCountryDelegation = campaignGroupSubmission.CampaignGroupCountryDelegation.Single(x => x.CountryDelegationId == submissionResult.CountryDelegationId);

    if (campaignErrors == null || campaignErrors.Count == 0)
    {
        campaignPublishedOK++;
        if (submissionResult.FeedType != EnumFeedType.FeedUpdateCampaign.ToString() ||
            campaignGroupCountryDelegation.PublicationStatus != CampaignMarketplaceStatus.Published.ToString())
        {
            campaignsSQLToCreateOrder.Add(campaignSubmission);
        }
        newFeedStatus = FeedStatus.ProcessedOK;
        newStatus = CampaignMarketplaceStatus.Published;
        //If it's an update, we dont set the published Date and the action UpdateCampaignMarketplace
        if (submissionResult.Update)
        {
            buscampaignsAction = CampaignActions.UpdateCampaignMarketplace;
        }
        //If it's an creation, we must set the published Date and the action PublishCampaignMarketplace
        else
        {
            buscampaignsAction = CampaignActions.PublishCampaignMarketplace;

            // Set publication date when published
            var currentTime = DateTime.Now.ToUniversalTime();
            campaignGroupCountryDelegation.PublicationDate = new DateTime(currentTime.Year, currentTime.Month, currentTime.Day, currentTime.Hour, currentTime.Minute, currentTime.Second);
        }
    }
    else
    {
        newFeedStatus = FeedStatus.ProcessedKO;
		errorBuilder.Append($"Errors:\"");
		

		foreach (var error in campaignErrors)
        {
			errorBuilder.Append($"{error.ErrorMessage};");
        }
		errorBuilder.Append("\"");
        newStatus = CampaignMarketplaceStatus.PublishingError;
        //If it's an update, always the status should be Published and we are sending the error through the SB. The action is UpdateCampaignMarketplace
        if (submissionResult.Update)
            //&& groupSQL?.SubmissionCampaignGroup?.Submission?.Requests?.FirstOrDefault()?.RequestTypeId != (int)RequestTypeEnum.CampaignReactivation)
        {
            buscampaignsAction = CampaignActions.UpdateCampaignMarketplace;
            //Updating it should be Published not Error!!!
            newStatus = CampaignMarketplaceStatus.Published;
        }
        //If it's a creation, the status should be PublishingError and we are sending the error through the SB. The action is PublishCampaignMarketplace
        else
        {
            buscampaignsAction = CampaignActions.PublishCampaignMarketplace;
        }
    }

    if(campaignWarnings != null && campaignWarnings.Count > 0)
    {
		errorBuilder.Append($",Warnings:\"");
        foreach (var warning in campaignWarnings)
        {
			errorBuilder.Append($"\t{warning.ErrorMessage};");
        }
		errorBuilder.Append("\"");
    }
	errorDetail = errorBuilder.ToString();
    campaignGroupCountryDelegation.PublicationStatus = newStatus.ToString();
    campaignGroupCountryDelegation.PublicationErrorDetail = errorDetail;
    campaignGroupCountryDelegation.SubmissionError = errorDetail;

    marketplaceId = campaignGroupSubmission.MarketplaceIdEnc;

    busCampaign = new CampaignMessage(buscampaignsAction, campaignSubmission.CampaignCountryId, campaignSubmission.LaunchDate, newStatus.ToString(), campaignSubmission.OmegaId, campaignSubmission.GroupSKU, campaignGroupSubmission.CampaignParent.SKU, marketplaceId)
    {
        ErrorDetail = errorDetail
    };
}