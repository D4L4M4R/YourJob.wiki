import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SpecialOfferComponent } from './special-offer.component';
import { FormControl, FormGroup } from '@angular/forms';
import { MatChipInputEvent, MatChipsModule } from '@angular/material/chips';
import { NoopAnimationsModule } from '@angular/platform-browser/animations';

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
