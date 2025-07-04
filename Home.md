En el test 'should call deletePricings on submit if samePricesAsGlobals is true' en la línea
mockCampaignModificationService.deletePricings.and.returnValue(of({}));
Me dice esto:

Property 'and' does not exist on type '(campaignId: string, marketplaceId: string, countrySource: string, hasChanged: boolean, draft: boolean) => Observable<any>'.ts(2339)

En el test 'should open modal with correct parameters on openModal', en la línea
const fakeEvent = { target: { getBoundingClientRect: () => ({ left: 100 }) } } as MouseEvent;

me dice esto:

Conversion of type '{ target: { getBoundingClientRect: () => { left: number; }; }; }' to type 'MouseEvent' may be a mistake because neither type sufficiently overlaps with the other. If this was intentional, convert the expression to 'unknown' first.
  Type '{ target: { getBoundingClientRect: () => { left: number; }; }; }' is missing the following properties from type 'MouseEvent': altKey, button, buttons, clientX, and 44 more.ts(2352)