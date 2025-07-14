Tengo esto:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { RouterTestingModule } from "@angular/router/testing";
import { PartnersDetailComponent } from './partners-detail.component';
import { MatDialogModule } from '@angular/material/dialog';
import { FormsModule } from '@angular/forms';
import { PartnersService } from '../partners.service';
import { of } from 'rxjs';

describe('PartnersDetailComponent', () => {
  let component: PartnersDetailComponent;
  let fixture: ComponentFixture<PartnersDetailComponent>;
  let mockService: jasmine.SpyObj<PartnersService>;

  beforeEach(async () => {
    mockService = jasmine.createSpyObj(['getPartner']);
    await TestBed.configureTestingModule({
      imports: [MatDialogModule, FormsModule, RouterTestingModule],
      declarations: [PartnersDetailComponent],
      providers: [
        { provide: PartnersService, useValue: mockService }
      ]
    })
      .compileComponents();

    fixture = TestBed.createComponent(PartnersDetailComponent);
    component = fixture.componentInstance;
    mockService.getPartner.and.returnValue(of({}));
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should load partner and settings', () => {
    const partnerMock = {
      code: 'ABC123',
      name: 'Partner Example',
      settings: {
        setting1: 'value1',
        setting2: 'value2'
      }
    };

    spyOn<any>(component, 'onSaveError');
    spyOn(console, 'log');

    mockService.getPartner.and.returnValue(of(partnerMock));

    component.getPartner('ABC123');

    expect(mockService.getPartner).toHaveBeenCalledWith('ABC123');
    expect(component.partner).toEqual(partnerMock);
    expect(component.partnerSettings.length).toBe(2);
    expect(component.partnerSettings).toContain({ name: 'setting1', value: 'value1' });
    expect(component.partnerSettings).toContain({ name: 'setting2', value: 'value2' });
  });


  it('should call onSaveError if getPartner fails', () => {
    const errorMock = { friendlyMessage: 'Some error' };
    const onSaveErrorSpy = spyOn<any>(component, 'onSaveError');

    mockService.getPartner.and.returnValue(of().pipe(() => { throw errorMock }));

    component.getPartner('FAIL');

    expect(onSaveErrorSpy).toHaveBeenCalledWith(errorMock);
  });

});

Me lo arreglas?