it('should update existing marketplace in persistCampaignResolvedPricings', () => {
  component.marketplaceId = '123';
  component.campaignDetailResolved = {
    campaignDetail: {
      campaignMarketplaces: [{ marketplaceId: '123' }],
    }
  } as any;

  const lease = [{ pricingId: 'p1' }] as any;
  const loan = [{ pricingId: 'l1' }] as any;
  const sale = [{ pricingId: 's1' }] as any;
  const financeModes = ['Lease', 'Loan'];

  (component as any).persistCampaignResolvedPricings(lease, sale, loan, financeModes);

  const cm = component.campaignDetailResolved.campaignDetail!.campaignMarketplaces[0];
  expect(cm.loanPrices).toEqual(loan);
  expect(cm.salePrices).toEqual(sale);
  expect(cm.pricings).toEqual(lease);
  expect(cm.availableFinanceModes).toEqual(financeModes);
});
