Pasamos a ProcessCampaignOtherOperation. De aquí hay que cubrir este código:

case RequestTypeEnum rt when rt == RequestTypeEnum.CampaignReactivation:
case RequestTypeEnum rt2 when rt2 == RequestTypeEnum.SubmitCampaign:
    action = ManageSubmitCampaignInAGroup(errorDetail, campaignGroupSubmission, campaignsToCreateOrder, ref createAutoOrder, campaignGroupCountryDelegation, currentStatus);
    //Here it has sense to set the publication error detail
    campaignGroupCountryDelegation.PublicationErrorDetail = errorDetail;
    break;
case RequestTypeEnum rt when rt == RequestTypeEnum.ChangePrice:
    action = CampaignActions.UpdateCampaignMarketplace;
    //Updating the campaign not change the campaignGroupCountry delegation status
    campaignGroupCountryDelegation.PublicationStatus = currentStatus.ToString();
    break;                    
case RequestTypeEnum rt when rt == RequestTypeEnum.CampaignCloseOperation:
    action = CampaignActions.CloseOperation;
    //Updating the campaign not change the campaignGroupCountry delegation status
    campaignGroupCountryDelegation.PublicationStatus = currentStatus.ToString();                                        
    break;
case RequestTypeEnum rt when rt == RequestTypeEnum.ChangeStockCancelOrder:
case RequestTypeEnum rt2 when rt2 == RequestTypeEnum.ChangeStockDecrease:
case RequestTypeEnum rt3 when rt3 == RequestTypeEnum.ChangeStockIncrease:
case RequestTypeEnum rt4 when rt4 == RequestTypeEnum.ChangeStockNewOrder:                
default:
    action = CampaignActions.UpdateStock;
    if (currentStatus == CampaignMarketplaceStatus.UpdatingStock || 
        currentStatus == CampaignMarketplaceStatus.UpdatingStockNewCampaign)
    {
        campaignGroupCountryDelegation.PublicationStatus = CampaignMarketplaceStatus.Published.ToString();
    }
    else
    {
        //Updating the campaign not change the campaignGroupCountry delegation status
        campaignGroupCountryDelegation.PublicationStatus = currentStatus.ToString();
    }
    break;