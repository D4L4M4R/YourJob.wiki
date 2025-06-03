Ahora vamos con este:

        internal protected virtual CampaignActions ManageSubmitCampaignInAGroup(string errorDetail, CampaignGroupSubmission campaignGroupSubmission, List<CampaignGroupSubmission.CampaignSubmission> campaignsToCreateOrder, ref bool createAutoOrder, CampaignGroupFeeds.CountryDelegationFeed campaignGroupCountryDelegation, CampaignMarketplaceStatus currentStatus)
        {
            CampaignActions action = CampaignActions.PublishCampaignMarketplace;
            switch (currentStatus)
            {
                case CampaignMarketplaceStatus cs when
                        cs == CampaignMarketplaceStatus.PublishingPendingToProcess:
                    var newPublicationStatus = string.IsNullOrWhiteSpace(errorDetail) ? CampaignMarketplaceStatus.Published.ToString() : CampaignMarketplaceStatus.PublishingError.ToString();

                    createAutoOrder &= newPublicationStatus == CampaignMarketplaceStatus.Published.ToString();

                    campaignGroupCountryDelegation.PublicationStatus = newPublicationStatus;
                    campaignGroupCountryDelegation.CancelPublicationDate = null;
                    if (newPublicationStatus == CampaignMarketplaceStatus.Published.ToString())
                        campaignGroupCountryDelegation.PublicationDate = DateTime.Now.ToUniversalTime();
                    break;
                //If the status is not PublishingPendingToProcess, we don't have to change anything
                default:
                    campaignGroupCountryDelegation.PublicationStatus = currentStatus.ToString();
                    break;
            }
            if (createAutoOrder)
            {
                var campaignToCreateOrder = campaignGroupSubmission.Campaigns?.FirstOrDefault(x => x.ValidationStatus == CampaignStatus.Created.ToString());
                if (campaignToCreateOrder != null)
                {
                    campaignsToCreateOrder.Add(campaignToCreateOrder);
                }
                else
                {
                    WriteLogHelper($"Error creating auto order for campaign group {campaignGroupSubmission.Id}: No created campaign found", "", LogCodes.Error);
                }
            }

            return action;
        }