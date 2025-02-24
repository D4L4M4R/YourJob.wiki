Tengo estos dos enumerados:

export enum PricingType {
    lease,
    loan,
    sale
}

export enum PopupCloneType {
    lease,
    loan,
    sale,
    metadata
}

En el control MarketplacePricingsComponent uso el enumerado PopupCloneType y en su html tengo lo siguiente

<pm-pricing-orchestrator [cloneType]="cloneType.lease">


Pero me da este error:

'cloneType' since it isn't a known property of 'pm-pricing-orchestrator'.
1. If 'pm-pricing-orchestrator' is an Angular component and it has 'cloneType' input, then verify that it is part of this module.
2. If 'pm-pricing-orchestrator' is a Web Component then add 'CUSTOM_ELEMENTS_SCHEMA' to the '@NgModule.schemas' of this component to suppress this message.
3. To allow any property add 'NO_ERRORS_SCHEMA' to the '@NgModule.schemas' of this component.

83                                                 <pm-pricing-orchestrator [cloneType]="cloneType.lease"
                                                                            ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
																			

Cómo puedo pasarle el enumerado a PricingOrchestratorComponent sin cambiar el tipo de este?