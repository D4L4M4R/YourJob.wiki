  it('should return early if duplicate lease/loan pricing is detected', () => {
    const formValue = {
      vat: 0.21,
      monthFee: 100,
      downPayment: 0,
      termInMonths: 12
    };
    component.status = FormStatus.New;
    component.pricingType = PricingType.sale;

    spyOn(component, 'checkDuplicateLeaseLoanPricing').and.returnValue(true);
    spyOn(component, 'checkDuplicateLeaseLoanId').and.returnValue(false);
    const saveSpy = spyOn(component as any, 'saveItem');
    const stopSpy = spyOn(component as any, 'stopEditing');

    component.form.setValue(formValue);
    component.savePricing();

    expect(component.form?.valid).toBeTrue();
    expect(saveSpy).not.toHaveBeenCalled();
    expect(stopSpy).not.toHaveBeenCalled();
  });




[PricingEditComponent](http://localhost:9876/context.html?spec=PricingEditComponent) > [should return early if duplicate lease/loan pricing is detected](http://localhost:9876/context.html?spec=PricingEditComponent%20should%20return%20early%20if%20duplicate%20lease%2Floan%20pricing%20is%20detected)
Expected spy saveItem not to have been called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/pricing-modification/pricing-orchestrator/pricing-edit/pricing-edit.component.spec.ts:347:25)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected spy stopEditing not to have been called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/campaign-modification/pricing-modification/pricing-orchestrator/pricing-edit/pricing-edit.component.spec.ts:348:25)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)