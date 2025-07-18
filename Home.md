import { ComponentFixture, TestBed } from '@angular/core/testing';
import { CountryComponent } from './country.component';
import { CountriesService } from './countries.service';
import { ActivatedRoute, Router } from '@angular/router';
import { of, throwError } from 'rxjs';
import { FormBuilder, ReactiveFormsModule } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { Country } from './country';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';

describe('CountryComponent logic', () => {
  let component: CountryComponent;
  let fixture: ComponentFixture<CountryComponent>;
  let mockService: jasmine.SpyObj<CountriesService>;
  let mockRouter: jasmine.SpyObj<Router>;

  beforeEach(() => {
    mockService = jasmine.createSpyObj('CountriesService', ['getOneCountry', 'saveCountry', 'updateCountry']);
    mockRouter = jasmine.createSpyObj('Router', ['navigate']);

    TestBed.configureTestingModule({
      imports: [ReactiveFormsModule],
      declarations: [CountryComponent],
      providers: [
        FormBuilder,
        { provide: CountriesService, useValue: mockService },
        { provide: Router, useValue: mockRouter },
        {
          provide: ActivatedRoute,
          useValue: {
            parent: {
              paramMap: of({ get: (key: string) => (key === 'code' ? 'ES' : null) })
            },
            paramMap: of({ get: (key: string) => (key === 'countryCode' ? 'FR' : null) })
          }
        },
        { provide: MatDialog, useValue: {} }
      ]
    });

    fixture = TestBed.createComponent(CountryComponent);
    component = fixture.componentInstance;
    component.countryForm = component['fb'].group({
      countryCode: ['FR'],
      name: ['France'],
      locale: ['fr'],
      active: [true],
      useIDFFunnel: [false]
    });
    fixture.detectChanges();
  });

  it('should call getCountry and display it', () => {
    const mockCountry = new Country('ES', 'FR', 'France', 'fr', true, false);
    mockService.getOneCountry.and.returnValue(of(mockCountry));
    component.getCountry('ES', 'FR');
    expect(mockService.getOneCountry).toHaveBeenCalledWith('ES', 'FR');
  });

  it('should unsubscribe from all on ngOnDestroy', () => {
    component['sub'] = { unsubscribe: jasmine.createSpy() } as any;
    component['sub2'] = { unsubscribe: jasmine.createSpy() } as any;
    component['sub3'] = { unsubscribe: jasmine.createSpy() } as any;
    component['sub4'] = { unsubscribe: jasmine.createSpy() } as any;
    component['sub5'] = { unsubscribe: jasmine.createSpy() } as any;

    component.ngOnDestroy();

    expect(component['sub']!.unsubscribe).toHaveBeenCalled();
    expect(component['sub2']!.unsubscribe).toHaveBeenCalled();
    expect(component['sub3']!.unsubscribe).toHaveBeenCalled();
    expect(component['sub4']!.unsubscribe).toHaveBeenCalled();
    expect(component['sub5']!.unsubscribe).toHaveBeenCalled();
  });

  it('should display country and set form', () => {
    const mockCountry = new Country('ES', 'FR', 'France', 'fr', true, false);
    component.displayCountry(mockCountry);
    expect(component.pageTitle).toBe('Edit Country: France');
    expect(component.countryForm.get('name')?.value).toBe('France');
  });

  it('should map country form to model', () => {
    const result = component.mapCountry(component.countryForm);
    expect(result.Name).toBe('France');
    expect(result.Locale).toBe('fr');
    expect(result.OwnerCode).toBe('ES');
  });

  it('should call saveCountry on onSubmit if new country', () => {
    component.country = new Country();
    spyOn(component as any, 'onSaveComplete');
    mockService.saveCountry.and.returnValue(of(new Country('ES', 'FR', 'France', 'fr', true, false)));

    component.onSubmit();

    expect(mockService.saveCountry).toHaveBeenCalled();
    expect((component as any).onSaveComplete).toHaveBeenCalled();
  });

  it('should call updateCountry on onSubmit if existing country', () => {
    component.country = new Country('ES', 'FR', 'France', 'fr', true, false);
    spyOn(component as any, 'onSaveComplete');
    mockService.updateCountry.and.returnValue(of(new Country('ES', 'FR', 'France', 'fr', true, false)));

    component.onSubmit();

    expect(mockService.updateCountry).toHaveBeenCalled();
    expect((component as any).onSaveComplete).toHaveBeenCalled();
  });

  it('should show dialog if form is invalid on onSubmit', () => {
    spyOn(component as any, 'openDialog');
    component.countryForm.get('name')?.setValue('');
    component.onSubmit();
    expect((component as any).openDialog).toHaveBeenCalledWith('Review the required parameters');
  });

  it('should reset form and navigate on onSaveComplete', () => {
    spyOn(component as any, 'openDialog');
    component.onSaveComplete(new Country('ES', 'FR', 'France', 'fr', true, false));
    expect(component.countryForm.pristine).toBeTrue();
    expect(mockRouter.navigate).toHaveBeenCalledWith(['/owners/ES', 'countries']);
    expect((component as any).openDialog).toHaveBeenCalledWith('New country saved correctly');
  });
});
