Se me está alargando mucho. No voy a seguir con el método Run. Pasamos al siguiente (si no está cubierto ya con los tests Run_WhenNoCampaignOffers_ShouldWriteLogAndReturn y Run_WhenNoErrors_ShouldSetPublishedStatus):


internal protected virtual void FillObjectsProcessResultFeed(SubmissionResult submissionResult, out CampaignOfferStatusEnum newStatus, ref FeedStatus newFeedStatus, out CampaignMessage busCampaign, out int campaignOfferPublishedOK, out string errorDetail, List<MarketplaceResultLine> campaignErrors, List<MarketplaceResultLine> campaignWarnings, CampaignOfferSQL campaignOffer)
{
    campaignOfferPublishedOK = 0;
    errorDetail = string.Empty;
    CampaignActions buscampaignsAction = CampaignActions.PublishCampaignOfferMarketplace;
    CampaignOfferStatusEnum offerPreviousStatus = (CampaignOfferStatusEnum)Enum.Parse(typeof(CampaignOfferStatusEnum), campaignOffer.Status);

    if (campaignErrors == null || campaignErrors.Count == 0)
    {
        campaignOfferPublishedOK++;
        newFeedStatus = FeedStatus.ProcessedOK;

        //Set new status according to previous status
        switch (offerPreviousStatus)
        {
            case CampaignOfferStatusEnum.PublishingPendingToProcess:
                newStatus = CampaignOfferStatusEnum.Published;
                break;
            case CampaignOfferStatusEnum.CancelPendingToProcess:
                newStatus = CampaignOfferStatusEnum.Cancelled;
                break;
            default:
                newStatus = offerPreviousStatus;
                break;
        }

        // get campaign publication date when published
        var currentTime = DateTime.Now.ToUniversalTime();
    }
    else
    {
        newFeedStatus = FeedStatus.ProcessedKO;
        errorDetail = $"Errors:\"";
        foreach (var error in campaignErrors)
        {
            errorDetail += $"{error.ErrorMessage};";
        }
        errorDetail += "\"";

        //Set new status according to previous status
        switch (offerPreviousStatus)
        {
            case CampaignOfferStatusEnum.PublishingPendingToProcess:
                newStatus = CampaignOfferStatusEnum.PublishingError;
                break;
            case CampaignOfferStatusEnum.CancelPendingToProcess:
                newStatus = CampaignOfferStatusEnum.CancelError;
                break;
            default:
                newStatus = offerPreviousStatus;
                break;
        }
    }

    if (campaignWarnings != null && campaignWarnings.Count > 0)
    {
        errorDetail += $",Warnings:\"";
        foreach (var warning in campaignWarnings)
        {
            errorDetail += $"\t{warning.ErrorMessage};";
        }
        errorDetail += "\"";
    }

    campaignOffer.Status = newStatus.ToString();
    campaignOffer.Campaign.SetErrorDetail(errorDetail);
    var campaignSQL = campaignOffer.Campaign;
    busCampaign = new CampaignMessage(buscampaignsAction, campaignSQL.CampaignCountryId, campaignSQL.LaunchDate, newStatus.ToString(), campaignSQL.OmegaId, campaignSQL.CampaignGroup.SKU, campaignSQL.CampaignGroup.Car.CampaignParent.SKU)
    {
        ErrorDetail = errorDetail
    };
}