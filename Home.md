Ahora este método:

        private void ManageCancelCampaign(string errorDetail, CampaignGroupFeeds.CountryDelegationFeed campaignGroupCountryDelegation, CampaignMarketplaceStatus currentStatus)
        {
            switch (currentStatus)
            {
                case CampaignMarketplaceStatus cs when cs == CampaignMarketplaceStatus.CancellationRequested:
                    var newCancelStatus = string.IsNullOrWhiteSpace(errorDetail) ? CampaignMarketplaceStatus.Cancelled.ToString() : CampaignMarketplaceStatus.CancelError.ToString();

                    campaignGroupCountryDelegation.PublicationStatus = newCancelStatus;
                    if (newCancelStatus == CampaignMarketplaceStatus.Cancelled.ToString())
                        campaignGroupCountryDelegation.CancelPublicationDate = DateTime.Now.ToUniversalTime();
                    break;
                //If the status is not CancellationRequested, we don't have to change anything
                default:
                    campaignGroupCountryDelegation.PublicationStatus = currentStatus.ToString();
                    campaignGroupCountryDelegation.CancelPublicationDate = null;
                    break;
            }
        }      