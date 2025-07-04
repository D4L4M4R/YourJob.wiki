it('should create campaignMarketplaces array if undefined in persistCampaignResolvedPricings', () => {
  component.marketplaceId = 'xyz';
  component.campaignDetailResolved = {
    campaignDetail: {}
  } as any;

  const sale = [{ pricingId: 's1' }] as any;

  (component as any).persistCampaignResolvedPricings(undefined, sale, undefined, undefined);

  const cm = component.campaignDetailResolved.campaignDetail!.campaignMarketplaces![0];
  expect(cm.marketplaceId).toBe('xyz');
  expect(cm.salePrices).toEqual(sale);
});
