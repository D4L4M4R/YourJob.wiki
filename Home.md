[EditCountryDelegationEmailWizardComponent](http://localhost:9876/context.html?spec=EditCountryDelegationEmailWizardComponent) > [should assign country if only one is available](http://localhost:9876/context.html?spec=EditCountryDelegationEmailWizardComponent%20should%20assign%20country%20if%20only%20one%20is%20available)
Error: <spyOn> : onCountryChanged() method does not exist
Usage: spyOn(<object>, <methodName>)
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/owners/countryDelegationEmails/wizard/1-editCountryDelegationEmail-wizard/edit-countryDelegationEmail-wizard.component.spec.ts:174:5)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
[EditCountryDelegationEmailWizardComponent](http://localhost:9876/context.html?spec=EditCountryDelegationEmailWizardComponent) > [should map template form to EmailTemplate](http://localhost:9876/context.html?spec=EditCountryDelegationEmailWizardComponent%20should%20map%20template%20form%20to%20EmailTemplate)
Expected '1' to be 1.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/owners/countryDelegationEmails/wizard/1-editCountryDelegationEmail-wizard/edit-countryDelegationEmail-wizard.component.spec.ts:166:31)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)


Para el primer test no se puede hacer algo así?

let ownersServiceMock: jasmine.SpyObj<OwnersService>;
ownersServiceMock = jasmine.createSpyObj(['onCountryChanged']);