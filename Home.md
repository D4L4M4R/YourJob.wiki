public async Task Run(SubmissionResult submissionResult)
{
    List<CampaignOfferSQL> campaignOffers = null;
    List<string> campaignsProcessed = null;
    List<ProcessBusBase> busCampaigns = null;
    List<CampaignOfferSQL> campaignOffersSQLProcessed = null;
    ProcessSubmissionData processSubmissionData = null;
    campaignsSQLToCreateOrder = new List<CampaignSQL>();
    CampaignOfferStatusEnum newStatus = CampaignOfferStatusEnum.Published;
    FeedStatus newFeedStatus = FeedStatus.ProcessedOK;
    string campaignId = string.Empty;
    CampaignMessage busCampaign = null;
    int campaignOfferPublishedOK = 0;
    var errorDetail = string.Empty;

    int submissionId = submissionResult.SubmissionId;
    string feedSubmissionId = submissionResult.FeedSubmissionId;
    int countryDelegationId = submissionResult.CountryDelegationId;
    string country = submissionResult.Country;
    string parentSku = string.Empty;

    campaignOffers = await GetCampaignOffersReal(submissionId, countryDelegationId);

    busCampaigns = new List<ProcessBusBase>();
    campaignOffersSQLProcessed = new List<CampaignOfferSQL>();            
    campaignsProcessed = new List<string>();

    if (campaignOffers?.Count > 0)
    {
        #region Only for testing purposes
        //----------------------------------------------
        //submissionResult.CampaignSubmitError = new List<CampaignSubmissionResultError>()
        //{
        //    new CampaignSubmissionResultError()
        //    {
        //        Errors = new List<SubmissionErrorInfo>()
        //        {
        //            new SubmissionErrorInfo()
        //            {
        //                ErrorCode = "234324",
        //                ErrorMessage = "Error de prueba",
        //                ErrorType = "Tipo de prueba"
        //            }
        //        },
        //        OriginalRecordNumber = 1,
        //        Sku = "32432423"                    
        //    }
        //};
        //submissionResult.RecordsSuccessful = 0;
        //-----------------------------------------------
        #endregion
        foreach (var campaignOffer in campaignOffers)
        {
            List<MarketplaceResultLine> campaignOfferErrors = null;
            List<MarketplaceResultLine> campaignOfferWarnings = null;

            if (submissionResult.MarketplaceResult != null && submissionResult.MarketplaceResult is MarketplaceResultCampaign)
            {
                campaignOfferErrors = (submissionResult.MarketplaceResult as MarketplaceResultCampaign).GetErrorsByIdentification(campaignOffer.Campaign.CampaignGroup.SKU, EnumErrorType.Error);
                campaignOfferWarnings = (submissionResult.MarketplaceResult as MarketplaceResultCampaign).GetErrorsByIdentification(campaignOffer.Campaign.CampaignGroup.SKU, EnumErrorType.Warning);
            }

            FillObjectsProcessResultFeed(submissionResult, out newStatus, ref newFeedStatus, out busCampaign, out campaignOfferPublishedOK, out errorDetail, campaignOfferErrors, campaignOfferWarnings, campaignOffer);

            
            campaignOffer.Status = newStatus.ToString();
            campaignOffersSQLProcessed.Add(campaignOffer);                    

            busCampaigns.Add(new ProcessBusBase()
            {
                BusEntity = busCampaign,
                Locale = submissionResult.OwnerSubscriptionFilter
            });
            _plasmaLogger.WriteLog(submissionId.ToString(), LogCodes.SubmitCreateCampaignFeeds, "", $"current bus campaigns {busCampaigns.Count}");
        }
    }
    else
    {
        _plasmaLogger.WriteLog(submissionId.ToString(), LogCodes.SubmitCreateCampaignFeeds, "", $"There is no campaignsGroupsSQL to process SubmissionId:{submissionResult.SubmissionId} CD:{submissionResult.CountryDelegationId}");
    }            

    //If feed status is KO
    if (newFeedStatus == FeedStatus.ProcessedKO)
    {
        //Update in cosmos the response result
        await UpdateErrorResponseFlatFile(submissionResult);
    }

    processSubmissionData = new ProcessSubmissionData()
    {
        Country = country ?? countryDelegationId.ToString(),
        SubmissionId = submissionId,
        Status = newFeedStatus,
        Campaigns = null,
        CampaignOffers = campaignOffersSQLProcessed,
        MarketplaceSubmissionId = feedSubmissionId,
        ValidItems = campaignOfferPublishedOK
    };
    await StoreSubmitCampaignResult(processSubmissionData, busCampaigns, ActionEvolution.CampaignOfferFeedProcessed, "ProcessFeedCampaignOffer", countryDelegationId);
}