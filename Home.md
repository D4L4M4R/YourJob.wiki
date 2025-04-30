Si antes tenía esto en el servicio:

  updateCampaignAllInfo(
    campaign: CampaignEdit,
    pricings: PricingDetail[] | undefined,
    loanPricings: LoanDetail[] | undefined,
    salePrices: SalePriceDetail[] | undefined,
    images: ImageDetail[],
    modifications: TabType[]
  ): Observable<{ campaign: any, images: any, lease: any, sale: any, loan: any } | EntityTrackerError> {

    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });

    const campaignHasChanged = modifications.includes(TabType.Metadata);
    const leasingPricingHasChanged = modifications.includes(TabType.LeasingPrices);
    const salePricesHasChanged = modifications.includes(TabType.SalePrices);
    const loanPricingHasChanged = modifications.includes(TabType.LoanPrices);
    const imagesHasChanged = modifications.includes(TabType.Images);
    console.log("draft:"+this.isDraft);
    return forkJoin({
      campaign: this.updateCampaignMetadata(campaign, campaignHasChanged, headers),
      lease: this.storeLeasePricing(pricings, campaign.campaignId, campaign.countrySource, leasingPricingHasChanged, headers),
      sale: this.storeSalePricing(salePrices, campaign.campaignId, campaign.countrySource, salePricesHasChanged, headers),
      loan: this.storeLoanPricing(loanPricings, campaign.campaignId, campaign.countrySource, loanPricingHasChanged, headers),
      images: this.updateImages(images, campaign.campaignId, campaign.countrySource, imagesHasChanged, headers),
    });
  }

y hacía esta comprobación:

  private ProcessPublishedCampaign(currentDataToSave: CampaignModificationEntity, campaign: CampaignDetail, modifications: TabType[]) {
    let campaignEdit = this.campaignModificationMapperService.mapDataToCampaignEdit(currentDataToSave, campaign);
    if (campaignEdit && currentDataToSave?.images) {
      this.subModify = this.campaignModificationService.updateCampaignAllInfo(campaignEdit,
        [...currentDataToSave.leasingPrices ?? []],
        [...currentDataToSave.loanPrices ?? []],
        [...currentDataToSave.salePrices ?? []],
        [...currentDataToSave.images ?? []],
        modifications).subscribe(
          {
            next: (data: { campaign: any; images: any; lease: any; sale: any; loan: any; } | EntityTrackerError) => {
              if ('campaign' in data && 'images' in data && 'lease' in data && 'sale' in data && 'loan' in data) {
                if (data.campaign.status == EnumStatusApiCall.OK &&
                  data.images.status == EnumStatusApiCall.OK &&
                  data.lease.status == EnumStatusApiCall.OK &&
                  data.sale.status == EnumStatusApiCall.OK &&
                  data.loan.status == EnumStatusApiCall.OK) {
                  this.onSaveComplete();
                }
              }
              this.resetCalls(data);
              this.openResumeCallApiDialog(data);
              if (this.campaignDetailResolved && this.campaignDetailResolved.campaignModificationEntity && this.campaignDetailResolved.campaignDetail) {
                //Persist changes to campaignDetail
                this.campaignModificationMapperService.mapCampaignModificationEntityToCampaignDetail(this.campaignDetailResolved.campaignModificationEntity, this.campaignDetailResolved.campaignDetail);
              }
            },
            error: (error: EntityTrackerError) => this.onSaveErrorSummary(error)
          }
        );
    }
    else {
      this.openDialog('No data to store. Ask support for assistance');
    }
  }


Si yo quiero llamar a este método:

  updateCampaignDetail(
    campaign: CampaignCreation
  ): Observable<any | EntityTrackerError> {
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });

    let url = `${environment.uriOmega}Campaigns/${campaign.campaignId}?countrySource=${campaign.countrySource}`;

    return this.http.put(url, campaign, { headers: headers, responseType: 'text' as 'json' }).pipe(
      map(response => this.handleResponse(response)), catchError(this.handleHttpErrorWithNoError));
  }

desde aquí:

  private ProcessPublishingErrorCampaign(currentDataToSave: CampaignModificationEntity, campaign: CampaignDetail) {
    let campaignCreation = this.campaignModificationMapperService.mapDataToCampaignCreation(currentDataToSave, campaign);
    
    if (campaignCreation) {
      this.subModify = this.campaignModificationService.updateCampaignDetail(campaignCreation).subscribe(
        {
          next: (data: { campaign: any; images: any; lease: any; sale: any; loan: any; } | EntityTrackerError) => {
            if ('campaign' in data && 'images' in data && 'lease' in data && 'sale' in data && 'loan' in data) {
              if (data.campaign.status == EnumStatusApiCall.OK &&
                data.images.status == EnumStatusApiCall.OK &&
                data.lease.status == EnumStatusApiCall.OK &&
                data.sale.status == EnumStatusApiCall.OK &&
                data.loan.status == EnumStatusApiCall.OK) {
                this.onSaveComplete();
              }
            }
            this.resetCalls(data);
            this.openResumeCallApiDialog(data);
            if (this.campaignDetailResolved && this.campaignDetailResolved.campaignModificationEntity && this.campaignDetailResolved.campaignDetail) {
              //Persist changes to campaignDetail
              this.campaignModificationMapperService.mapCampaignModificationEntityToCampaignDetail(this.campaignDetailResolved.campaignModificationEntity, this.campaignDetailResolved.campaignDetail);
            }
          },
          error: (error: EntityTrackerError) => this.onSaveErrorSummary(error)
        }
      );
    }
    else {
      this.openDialog('No data to store. Ask support for assistance');
    }
  }

Cómo adapto el método para comprobar que la respuesta ha sido ok?