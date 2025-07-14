import { ComponentFixture, TestBed } from '@angular/core/testing';
import { PartnersComponent } from './partners.component';
import { PartnersService } from '../partners.service';
import { ActivatedRoute, Router } from '@angular/router';
import { of } from 'rxjs';
import { ReactiveFormsModule, FormsModule } from '@angular/forms';
import { MatDialogModule } from '@angular/material/dialog';
import { RouterTestingModule } from '@angular/router/testing';
import { Partner } from '../partner';

describe('PartnersComponent', () => {
  let component: PartnersComponent;
  let fixture: ComponentFixture<PartnersComponent>;
  let mockService: jasmine.SpyObj<PartnersService>;
  let router: Router;

  beforeEach(async () => {
    mockService = jasmine.createSpyObj('PartnersService', ['getPartner', 'savePartner', 'updatePartner']);

    await TestBed.configureTestingModule({
      declarations: [PartnersComponent],
      imports: [
        ReactiveFormsModule,
        FormsModule,
        MatDialogModule,
        RouterTestingModule
      ],
      providers: [
        { provide: PartnersService, useValue: mockService },
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => '0' }) // simulate route param 'code' === '0'
          }
        }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(PartnersComponent);
    component = fixture.componentInstance;
    router = TestBed.inject(Router);

    // mock partner with id '0' for creation
    mockService.getPartner.and.returnValue(of(new Partner('0', '', '', '', '', '', false, {}, '', false)));

    fixture.detectChanges(); // triggers ngOnInit
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should call savePartner if id === "0" on submit', () => {
    const partnerResult = new Partner('1', 'CODE', 'Name', 'es', 'ES', '', false, {}, 'tenant', false);
    mockService.savePartner.and.returnValue(of(partnerResult));
    spyOn(component as any, 'onSaveComplete');

    // Simular formulario válido
    component.partnerSettings.clear();
    component.partnerSettings.push(component.buildSetting('setting1', 'value1'));

    component.partnersForm.setValue({
      id: '0',
      Code: 'CODE',
      name: 'Name',
      locale: 'es',
      CountrySource: 'ES',
      countryURL: '',
      isSync: false,
      settings: [{ name: 'setting1', value: 'value1' }],
      tenant: 'tenant',
      waitForValidation: false
    });

    component.partner = new Partner('0', '', '', '', '', '', false, {}, '', false);

    component.onSubmit();

    expect(mockService.savePartner).toHaveBeenCalled();
    expect((component as any).onSaveComplete).toHaveBeenCalledWith(partnerResult);
  });

  it('should call updatePartner if id !== "0" on submit', () => {
    const partnerResult = new Partner('1', 'CODE', 'Name', 'es', 'ES', '', false, {}, 'tenant', false);
    mockService.updatePartner.and.returnValue(of(partnerResult));
    spyOn(component as any, 'onSaveComplete');

    component.partnerSettings.clear();
    component.partnerSettings.push(component.buildSetting('setting1', 'value1'));

    component.partnersForm.setValue({
      id: '1',
      Code: 'CODE',
      name: 'Name',
      locale: 'es',
      CountrySource: 'ES',
      countryURL: '',
      isSync: false,
      settings: [{ name: 'setting1', value: 'value1' }],
      tenant: 'tenant',
      waitForValidation: false
    });

    component.partner = new Partner('1', 'CODE', 'Name', 'es', 'ES', '', false, {}, 'tenant', false);

    component.onSubmit();

    expect(mockService.updatePartner).toHaveBeenCalled();
    expect((component as any).onSaveComplete).toHaveBeenCalledWith(partnerResult);
  });
});
