import { ComponentFixture, TestBed } from '@angular/core/testing';
import { RouterTestingModule } from "@angular/router/testing";
import { PartnersDetailComponent } from './partners-detail.component';
import { MatDialogModule } from '@angular/material/dialog';
import { FormsModule } from '@angular/forms';
import { PartnersService } from '../partners.service';
import { of, throwError } from 'rxjs';
import { Partner } from '../partner';

describe('PartnersDetailComponent', () => {
  let component: PartnersDetailComponent;
  let fixture: ComponentFixture<PartnersDetailComponent>;
  let mockService: jasmine.SpyObj<PartnersService>;

  beforeEach(async () => {
    // Crear el spy del servicio con método getPartner
    mockService = jasmine.createSpyObj<PartnersService>('PartnersService', ['getPartner']);

    await TestBed.configureTestingModule({
      imports: [MatDialogModule, FormsModule, RouterTestingModule],
      declarations: [PartnersDetailComponent],
      providers: [
        { provide: PartnersService, useValue: mockService }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(PartnersDetailComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should load partner and settings', () => {
    const partnerMock = new Partner(
      'ABC123',
      'ABC123',
      'es-ES',
      'ES',
      'Partner Example',
      'notes',
      false,
      { setting1: 'value1', setting2: 'value2' },
      undefined,
      false
    );

    spyOn<any>(component, 'onSaveError'); // evitar mostrar errores si fallara
    spyOn(console, 'log'); // evitar logs en consola del test

    mockService.getPartner.and.returnValue(of(partnerMock));

    component.getPartner('ABC123');

    expect(mockService.getPartner).toHaveBeenCalledWith('ABC123');
    expect(component.partner).toEqual(partnerMock);
    expect(component.partnerSettings.length).toBe(2);
    expect(component.partnerSettings).toContain({ name: 'setting1', value: 'value1' });
    expect(component.partnerSettings).toContain({ name: 'setting2', value: 'value2' });
  });

  it('should call onSaveError if getPartner fails', () => {
    const errorMock = { friendlyMessage: 'Some error' } as any;
    const onSaveErrorSpy = spyOn<any>(component, 'onSaveError');

    mockService.getPartner.and.returnValue(throwError(() => errorMock));

    component.getPartner('FAIL');

    expect(onSaveErrorSpy).toHaveBeenCalledWith(errorMock);
  });
});
