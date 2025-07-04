Este test:

  it('should uncheck all availability flags when onUseGlobal is true', () => {
    component.marketplaceId = '123';
    component.campaignMarketplaceDetailConfig = fakeCampaignMarketplaceDetailConfig;

    spyOn(component, 'onLeaseAvailableChange').and.callThrough();
    spyOn(component, 'onLoanAvailableChange').and.callThrough();
    spyOn(component, 'onSaleAvailableChange').and.callThrough();

    component.onUseGlobal(true);

    expect(component.campaignMarketplaceDetailConfig!.leaseAvailableChecked).toBeFalse();
    expect(component.campaignMarketplaceDetailConfig!.loanAvailableChecked).toBeFalse();
    expect(component.campaignMarketplaceDetailConfig!.saleAvailableChecked).toBeFalse();

    expect(component.onLeaseAvailableChange).toHaveBeenCalledWith(false);
    expect(component.onLoanAvailableChange).toHaveBeenCalledWith(false);
    expect(component.onSaleAvailableChange).toHaveBeenCalledWith(false);
  });

Me da estos errores:

[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent) > [should uncheck all availability flags when onUseGlobal is true](http://localhost:9876/context.html?spec=MarketplacePricingsComponent%20should%20uncheck%20all%20availability%20flags%20when%20onUseGlobal%20is%20true)
Expected undefined to be false.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/pricing-modification/per-channel/marketplace-pricings/marketplace-pricings.component.spec.ts:376:78)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected undefined to be false.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/pricing-modification/per-channel/marketplace-pricings/marketplace-pricings.component.spec.ts:377:77)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected undefined to be false.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/pricing-modification/per-channel/marketplace-pricings/marketplace-pricings.component.spec.ts:378:77)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)