En:

  it('should call deletePartner and getPartners if user confirms', () => {
    spyOn(window, 'confirm').and.returnValue(true);
    const getPartnersSpy = spyOn(component, 'getPartners');
    mockService.deletePartner = jasmine.createSpy().and.returnValue(of({}));

    component.deletePartner('Partner Name', '123');

    expect(mockService.deletePartner).toHaveBeenCalledWith('123');
    expect(getPartnersSpy).toHaveBeenCalled();
    expect(component['openDialog']).toHaveBeenCalledWith('Partner Partner Name deleted correctly');
  });

Me dice esto:

[PartnersListComponent](http://localhost:9876/context.html?spec=PartnersListComponent) > [should call deletePartner and getPartners if user confirms](http://localhost:9876/context.html?spec=PartnersListComponent%20should%20call%20deletePartner%20and%20getPartners%20if%20user%20confirms)
Error: <toHaveBeenCalledWith> : Expected a spy, but got Function.
Usage: expect(<spyObj>).toHaveBeenCalledWith(...arguments)
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/partners/partners-list/partners-list.component.spec.ts:63:37)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)