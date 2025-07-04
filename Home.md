En este test:

  it('should reset checks when onUseGlobal is true', () => {
    spyOn(component, 'onLeaseAvailableChange').and.callThrough();
    spyOn(component, 'onLoanAvailableChange').and.callThrough();
    spyOn(component, 'onSaleAvailableChange').and.callThrough();

    component.onUseGlobal(true);

    expect(fakeCampaignMarketplaceDetailConfig.leaseAvailableChecked).toBeFalse();
    expect(fakeCampaignMarketplaceDetailConfig.loanAvailableChecked).toBeFalse();
    expect(fakeCampaignMarketplaceDetailConfig.saleAvailableChecked).toBeFalse();

    expect(component.onLeaseAvailableChange).toHaveBeenCalled();
    expect(component.onLoanAvailableChange).toHaveBeenCalled();
    expect(component.onSaleAvailableChange).toHaveBeenCalled();
  });

Me devuelve esto:

Expected undefined to be false.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/pricing-modification/per-channel/marketplace-pricings/marketplace-pricings.component.spec.ts:238:71)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected undefined to be false.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/pricing-modification/per-channel/marketplace-pricings/marketplace-pricings.component.spec.ts:239:70)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected undefined to be false.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/pricing-modification/per-channel/marketplace-pricings/marketplace-pricings.component.spec.ts:240:70)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[MarketplacePricingsComponent](http://localhost:9876/context.html?spec=MarketplacePricingsComponent)