
ERROR
src/app/campaign-modification/pricing-modification/pricing-orchestrator/pricing-list/pricing-list.component.html:3:43 - error TS2322: Type 'SalePriceDetail[] | PricingDetail[]' is not assignable to type '(SalePriceDetail[] & NgIterable<SalePriceDetail>) | null | undefined'.

3         <ng-container *ngFor='let pricing of castedPricings, let i=index'>
                                            ~~

  src/app/campaign-modification/pricing-modification/pricing-orchestrator/pricing-list/pricing-list.component.ts:14:16
    14   templateUrl: './pricing-list.component.html',
                      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    Error occurs in the template of component PricingListComponent.