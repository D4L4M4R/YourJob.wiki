Ahora está así:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SpecialOfferComponent } from './special-offer.component';
import { FormControl, FormGroup } from '@angular/forms';
import { MatChipInputEvent, MatChipsModule } from '@angular/material/chips';
import { NoopAnimationsModule } from '@angular/platform-browser/animations';
import { EventEmitter } from '@angular/core';

fdescribe('SpecialOfferComponent', () => {
  let component: SpecialOfferComponent;
  let fixture: ComponentFixture<SpecialOfferComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [SpecialOfferComponent],
      imports: [MatChipsModule, NoopAnimationsModule]
    }).compileComponents();

    fixture = TestBed.createComponent(SpecialOfferComponent);
    component = fixture.componentInstance;
    component.formGroup = new FormGroup({
      dummy: new FormControl('')
    });

    component.chips = {
      offerChips: [
        {
          fuels: ['diesel'],
          models: ['Focus'],
          locations: ['Spain']
        }
      ]
    };

    component.onActionInOffer = new EventEmitter();
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should emit remove model event', () => {
    spyOn(component.onActionInOffer, 'emit');
    component.removeModel('value1', 1);
    expect(component.onActionInOffer.emit).toHaveBeenCalledWith({
      index: 1, type: 'model', action: 'remove', value: 'value1'
    });
  });

  it('should emit add model event', () => {
    spyOn(component.onActionInOffer, 'emit');
    const chipEvent = { value: 'Audi', input: null } as unknown as MatChipInputEvent;
    component.addModel(chipEvent, 0);
    expect(component.onActionInOffer.emit).toHaveBeenCalledWith({
      index: 0, type: 'model', action: 'add', chipEvent
    });
  });

  it('should emit remove fuel event', () => {
    spyOn(component.onActionInOffer, 'emit');
    component.removeFuel('Diesel', 2);
    expect(component.onActionInOffer.emit).toHaveBeenCalledWith({
      index: 2, type: 'fuel', action: 'remove', value: 'Diesel'
    });
  });

  it('should emit add text event', () => {
    spyOn(component.onActionInOffer, 'emit');
    component.addText(1);
    expect(component.onActionInOffer.emit).toHaveBeenCalledWith({
      index: 1, type: 'text', action: 'add'
    });
  });

  it('should emit remove offer event', () => {
    spyOn(component.onActionInOffer, 'emit');
    component.removeOffer(3);
    expect(component.onActionInOffer.emit).toHaveBeenCalledWith({
      index: 3, type: 'offer', action: 'remove'
    });
  });

  it('should emit add location event', () => {
    spyOn(component.onActionInOffer, 'emit');
    const chipEvent = { value: 'Madrid', input: null } as unknown as MatChipInputEvent;
    component.addLocation(chipEvent, 4);
    expect(component.onActionInOffer.emit).toHaveBeenCalledWith({
      index: 4, type: 'location', action: 'add', chipEvent
    });
  });

  it('should emit add fuel event', () => {
    spyOn(component.onActionInOffer, 'emit');
    const chipEvent = { value: 'Hybrid', input: null } as unknown as MatChipInputEvent;
    component.addFuel(chipEvent, 5);
    expect(component.onActionInOffer.emit).toHaveBeenCalledWith({
      index: 5, type: 'fuel', action: 'add', chipEvent
    });
  });

  it('should emit remove location event', () => {
    spyOn(component.onActionInOffer, 'emit');
    component.removeLocation('Valencia', 6);
    expect(component.onActionInOffer.emit).toHaveBeenCalledWith({
      index: 6, type: 'location', action: 'remove', value: 'Valencia'
    });
  });
});


Y sigue igual. Me da estos errores:

[SpecialOfferComponent](http://localhost:9876/context.html?spec=SpecialOfferComponent) > [should emit add fuel event](http://localhost:9876/context.html?spec=SpecialOfferComponent%20should%20emit%20add%20fuel%20event)
Expected spy emit to have been called with:
  [ Object({ index: 5, type: 'fuel', action: 'add', chipEvent: Object({ value: 'Hybrid', input: null }) }) ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/special-offers-wizard/special-offer/special-offer.component.spec.ts:96:44)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[SpecialOfferComponent](http://localhost:9876/context.html?spec=SpecialOfferComponent) > [should emit remove location event](http://localhost:9876/context.html?spec=SpecialOfferComponent%20should%20emit%20remove%20location%20event)
Expected spy emit to have been called with:
  [ Object({ index: 6, type: 'location', action: 'remove', value: 'Valencia' }) ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/special-offers-wizard/special-offer/special-offer.component.spec.ts:104:44)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[SpecialOfferComponent](http://localhost:9876/context.html?spec=SpecialOfferComponent) > [should emit remove model event](http://localhost:9876/context.html?spec=SpecialOfferComponent%20should%20emit%20remove%20model%20event)
Expected spy emit to have been called with:
  [ Object({ index: 1, type: 'model', action: 'remove', value: 'value1' }) ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/special-offers-wizard/special-offer/special-offer.component.spec.ts:45:44)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[SpecialOfferComponent](http://localhost:9876/context.html?spec=SpecialOfferComponent) > [should emit remove offer event](http://localhost:9876/context.html?spec=SpecialOfferComponent%20should%20emit%20remove%20offer%20event)
Expected spy emit to have been called with:
  [ Object({ index: 3, type: 'offer', action: 'remove' }) ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/special-offers-wizard/special-offer/special-offer.component.spec.ts:78:44)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[SpecialOfferComponent](http://localhost:9876/context.html?spec=SpecialOfferComponent) > [should emit add location event](http://localhost:9876/context.html?spec=SpecialOfferComponent%20should%20emit%20add%20location%20event)
Expected spy emit to have been called with:
  [ Object({ index: 4, type: 'location', action: 'add', chipEvent: Object({ value: 'Madrid', input: null }) }) ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/special-offers-wizard/special-offer/special-offer.component.spec.ts:87:44)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[SpecialOfferComponent](http://localhost:9876/context.html?spec=SpecialOfferComponent) > [should emit add model event](http://localhost:9876/context.html?spec=SpecialOfferComponent%20should%20emit%20add%20model%20event)
Expected spy emit to have been called with:
  [ Object({ index: 0, type: 'model', action: 'add', chipEvent: Object({ value: 'Audi', input: null }) }) ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/special-offers-wizard/special-offer/special-offer.component.spec.ts:54:44)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[SpecialOfferComponent](http://localhost:9876/context.html?spec=SpecialOfferComponent) > [should emit remove fuel event](http://localhost:9876/context.html?spec=SpecialOfferComponent%20should%20emit%20remove%20fuel%20event)
Expected spy emit to have been called with:
  [ Object({ index: 2, type: 'fuel', action: 'remove', value: 'Diesel' }) ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/special-offers-wizard/special-offer/special-offer.component.spec.ts:62:44)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[SpecialOfferComponent](http://localhost:9876/context.html?spec=SpecialOfferComponent) > [should emit add text event](http://localhost:9876/context.html?spec=SpecialOfferComponent%20should%20emit%20add%20text%20event)
Expected spy emit to have been called with:
  [ Object({ index: 1, type: 'text', action: 'add' }) ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/special-offers-wizard/special-offer/special-offer.component.spec.ts:70:44)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)