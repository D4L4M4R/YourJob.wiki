onSubmit() {
    let keepGoing: Boolean = true;

    this.marketplaceDelegationForm.markAllAsTouched();

    if (this.create) {
      this.marketplaceDelegationForm.value.CarMarketplaceId = this.selectedCarMarketplaceId.split("$")[0];
      this.marketplaceDelegationForm.value.MarketplaceId = this.selectedMarketplaceId;
    }

    if (this.marketplaceDelegationForm.value.CarMarketplaceId == '' || this.marketplaceDelegationForm.value.MarketplaceId == '') {
      keepGoing = false;
    }

    if (keepGoing && this.marketplaceDelegationForm.valid) {
      let newMarketplaceDelegation = new MarketplaceDelegation(
        this.marketplaceDelegation ? this.marketplaceDelegation.Id : 0,
        this.marketplaceDelegationForm.value['ApiUrl'],
        this.marketplaceDelegationForm.value['Name'],
        this.marketplaceDelegationForm.value['RecomendedBrowseNodes'],
        this.marketplaceDelegationForm.value['CarMarketplaceId'],
        this.marketplaceDelegationForm.value['CarMarketplaceName'],
        this.marketplaceDelegationForm.value['MarketplaceId'],
        this.marketplaceDelegationForm.value['MarketplaceType'],
        this.marketplaceDelegationForm.value['LogoUrl'],
        [],
      );

      let restrictions = this.marketplaceDelegationForm.value['restrictions'];

      if (restrictions && restrictions !== undefined) {
        restrictions.forEach((restriction: Restriction) => {
          newMarketplaceDelegation.restrictions?.push(restriction);
        });
      }

      if (this.marketplaceDelegation!.Id === 0) {
        this.saveSub = this.marketplaceDelegationService.saveMarketplaceDelegation(newMarketplaceDelegation).subscribe(
          {
            next: (data: MarketplaceDelegation | EntityTrackerError) => this.onSaveComplete(<MarketplaceDelegation>data),
            error: (error: EntityTrackerError) => this.onSaveError(error)
          }
        );
      }
      else {
        newMarketplaceDelegation.Id = this.marketplaceDelegation!.Id;
        this.updateSub = this.marketplaceDelegationService.updateMarketplaceDelegation(newMarketplaceDelegation).subscribe(
          {
            next: (data: MarketplaceDelegation | EntityTrackerError) => this.onSaveComplete(<MarketplaceDelegation>data),
            error: (error: EntityTrackerError) => this.onSaveError(error)
          }
        );
      }
    }
    else {
      this.openDialog('Review the parameters. Some value are invalid.');
    }
  }


{
    "Id": 8,
    "ApiUrl": "https://mws-eu.amazonservices.com",
    "Name": "GermanyMK",
    "RecomendedBrowseNodes": "15106420031",
    "CarMarketplaceId": 1,
    "CarMarketplaceName": "Amazon",
    "MarketplaceId": "Mock",
    "MarketplaceType": "Amz",
    "LogoUrl": "https://www.aldautomotive.es/Portals/spain/ald_automotive_logo.png",
    "restrictions": [
        {
            "code": null,
            "name": "NumberOfDoors",
            "required": true
        },
        {
            "code": null,
            "name": "Title",
            "required": false
        }
    ]
}