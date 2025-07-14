import { ComponentFixture, TestBed } from '@angular/core/testing';
import { PartnersComponent } from './partners.component';
import { PartnersService } from '../partners.service';
import { ActivatedRoute, Router } from '@angular/router';
import { of } from 'rxjs';
import { FormBuilder } from '@angular/forms';
import { MatDialogModule } from '@angular/material/dialog';
import { Partner } from '../partner';

describe('PartnersComponent', () => {
  let component: PartnersComponent;
  let fixture: ComponentFixture<PartnersComponent>;
  let mockPartnersService: jasmine.SpyObj<PartnersService>;
  let mockRouter = { navigate: jasmine.createSpy('navigate') };
  let activatedRouteStub = {
    paramMap: of({ get: () => '0' })
  };

  beforeEach(async () => {
    mockPartnersService = jasmine.createSpyObj('PartnersService', ['getPartner', 'savePartner', 'updatePartner']);

    await TestBed.configureTestingModule({
      declarations: [PartnersComponent],
      imports: [MatDialogModule],
      providers: [
        { provide: PartnersService, useValue: mockPartnersService },
        { provide: ActivatedRoute, useValue: activatedRouteStub },
        { provide: Router, useValue: mockRouter },
        FormBuilder
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(PartnersComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create the component', () => {
    expect(component).toBeTruthy();
  });

  it('should initialize form and call getPartner on ngOnInit', () => {
    const partnerSpy = spyOn(component, 'getPartner');
    component.ngOnInit();
    expect(component.partnersForm).toBeDefined();
    expect(partnerSpy).toHaveBeenCalledWith('0');
  });

  it('should call removeSetting on onSettingDeleted', () => {
    const spy = spyOn<any>(component, 'removeSetting');
    component.onSettingDeleted(1);
    expect(spy).toHaveBeenCalledWith(1);
  });

  it('should build a FormGroup for settings', () => {
    const group = component.buildSetting('a', 'b');
    expect(group.value).toEqual({ name: 'a', value: 'b' });
  });

  it('should add a setting FormGroup to the array', () => {
    component.initReactiveForm();
    const countBefore = component.partnerSettings.length;
    component.addSetting();
    expect(component.partnerSettings.length).toBe(countBefore + 1);
  });

  it('should get and display partner correctly', () => {
    const mockPartner = new Partner('0', 'CODE', 'Name', 'es', 'ES', '', false, { k1: 'v1' }, 'tenant', false);
    component.initReactiveForm();
    component.displayPartner(mockPartner);
    expect(component.partnerSettings.length).toBe(1);
    expect(component.pageTitle).toBe('Add Partner');
    expect(component.partnersForm.value.name).toBe('Name');
  });

  it('should call savePartner if id === "0" on submit', () => {
    const partner = new Partner('0', 'CODE', 'Name', 'es', 'ES', '', false, {}, 'tenant', false);
    component.partner = partner;
    component.initReactiveForm();
    component.partnersForm.setValue({
      id: '0',
      Code: 'CODE',
      name: 'Name',
      locale: 'es',
      CountrySource: 'ES',
      countryURL: '',
      isSync: false,
      settings: [],
      tenant: 'tenant',
      waitForValidation: false
    });
    mockPartnersService.savePartner.and.returnValue(of(partner));
    const saveSpy = spyOn<any>(component, 'onSaveComplete');
    component.onSubmit();
    expect(mockPartnersService.savePartner).toHaveBeenCalled();
    expect(saveSpy).toHaveBeenCalled();
  });

  it('should call updatePartner if id !== "0" on submit', () => {
    const partner = new Partner('123', 'CODE', 'Name', 'es', 'ES', '', false, {}, 'tenant', false);
    component.partner = partner;
    component.initReactiveForm();
    component.partnersForm.setValue({
      id: '123',
      Code: 'CODE',
      name: 'Name',
      locale: 'es',
      CountrySource: 'ES',
      countryURL: '',
      isSync: false,
      settings: [],
      tenant: 'tenant',
      waitForValidation: false
    });
    mockPartnersService.updatePartner.and.returnValue(of(partner));
    const updateSpy = spyOn<any>(component, 'onSaveComplete');
    component.onSubmit();
    expect(mockPartnersService.updatePartner).toHaveBeenCalled();
    expect(updateSpy).toHaveBeenCalled();
  });

  it('should show dialog if form is invalid', () => {
    const dialogSpy = spyOn<any>(component, 'openDialog');
    component.initReactiveForm();
    component.partnersForm.get('Code')?.setValue('');
    component.onSubmit();
    expect(dialogSpy).toHaveBeenCalledWith('Review the required parameters');
  });

  it('should load partner on getPartner call', () => {
    const partner = new Partner('0', 'CODE', 'Name', 'es', 'ES', '', false, {}, 'tenant', false);
    mockPartnersService.getPartner.and.returnValue(of(partner));
    const displaySpy = spyOn(component as any, 'displayPartner');
    component.getPartner('0');
    expect(displaySpy).toHaveBeenCalledWith(partner);
  });

});
