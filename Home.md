NG8002: Can't bind to 'cloneType' since it isn't a known property of 'pm-pricing-orchestrator'.
1. If 'pm-pricing-orchestrator' is an Angular component and it has 'cloneType' input, then verify that it is part of this module.
2. If 'pm-pricing-orchestrator' is a Web Component then add 'CUSTOM_ELEMENTS_SCHEMA' to the '@NgModule.schemas' of this component to suppress this message.
3. To allow any property add 'NO_ERRORS_SCHEMA' to the '@NgModule.schemas' of this component.

83                                                 <pm-pricing-orchestrator [cloneType]="cloneType.lease as unknown as PricingType"
                                                                            ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

  src/app/campaign-modification/pricing-modification/per-channel/marketplace-pricings/marketplace-pricings.component.ts:29:16
    29   templateUrl: './marketplace-pricings.component.html',
                      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    Error occurs in the template of component MarketplacePricingsComponent.
ERROR
src/app/campaign-modification/pricing-modification/per-channel/marketplace-pricings/marketplace-pricings.component.html:83:87 - error NG5002: Parser Error: Unexpected token 'as' at column 17 in [cloneType.lease as unknown as PricingType] in C:\Projects\Omega-Console-Ang\src\app\campaign-modification\pricing-modification\per-channel\marketplace-pricings\marketplace-pricings.component.html@82:86

83                                                 <pm-pricing-orchestrator [cloneType]="cloneType.lease as unknown as PricingType"
                                                                                         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

  src/app/campaign-modification/pricing-modification/per-channel/marketplace-pricings/marketplace-pricings.component.ts:29:16
    29   templateUrl: './marketplace-pricings.component.html',
                      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    Error occurs in the template of component MarketplacePricingsComponent.