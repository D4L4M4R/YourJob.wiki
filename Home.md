it('should add new marketplace in persistCampaignResolvedPricings if not found', () => {
  component.marketplaceId = '999';
  component.campaignDetailResolved = {
    campaignDetail: {
      campaignMarketplaces: []
    }
  } as any;

  const lease = [{ pricingId: 'p1' }] as any;

  (component as any).persistCampaignResolvedPricings(lease, undefined, undefined, undefined);

  const cm = component.campaignDetailResolved.campaignDetail!.campaignMarketplaces[0];
  expect(cm.marketplaceId).toBe('999');
  expect(cm.pricings).toEqual(lease);
});
