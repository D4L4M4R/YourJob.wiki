import { combineLatest } from 'rxjs';

ngOnInit(): void {
  this.sub = combineLatest([
    this.route.paramMap, 
    this.route.parent?.parent?.data ?? []
  ]).subscribe(([params, data]) => {
    const marketplaceId = params.get('marketplaceId');
    const resolvedData = data['resolvedData'];

    this.marketplaceId = marketplaceId ?? undefined;
    this.campaignDetail = resolvedData?.campaignDetail;
    this.campaignPricings = resolvedData?.campaignDetail?.pricings;
    // ...
    this.initializeMarketplaceDetail();
  });
}
