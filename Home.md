import { ComponentFixture, TestBed } from '@angular/core/testing';
import { CountriesDetailComponent } from './countries-detail.component';
import { ActivatedRoute, Router } from '@angular/router';
import { CountriesService } from './countries.service';
import { of } from 'rxjs';
import { Country } from './country';

describe('CountriesDetailComponent logic', () => {
  let component: CountriesDetailComponent;
  let fixture: ComponentFixture<CountriesDetailComponent>;
  let serviceSpy: jasmine.SpyObj<CountriesService>;
  let routerSpy: jasmine.SpyObj<Router>;

  beforeEach(() => {
    serviceSpy = jasmine.createSpyObj('CountriesService', ['getOneCountry']);
    routerSpy = jasmine.createSpyObj('Router', ['navigate']);

    TestBed.configureTestingModule({
      declarations: [CountriesDetailComponent],
      providers: [
        { provide: CountriesService, useValue: serviceSpy },
        { provide: Router, useValue: routerSpy },
        {
          provide: ActivatedRoute,
          useValue: {
            snapshot: {
              paramMap: {
                get: (key: string) => {
                  if (key === 'countryCode') return 'FR';
                  if (key === 'code') return 'ES';
                  return null;
                }
              }
            }
          }
        }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(CountriesDetailComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should call getOneCountry and assign country on getProduct', () => {
    const mockCountry: Country = { CountryCode: 'FR', Name: 'France' } as Country;
    serviceSpy.getOneCountry.and.returnValue(of(mockCountry));

    component.ownerCode = 'ES';
    component.getProduct('FR');

    expect(serviceSpy.getOneCountry).toHaveBeenCalledWith('ES', 'FR');
    expect(component.country).toEqual(mockCountry);
  });

  it('should navigate back on onBack', () => {
    component.ownerCode = 'ES';
    component.onBack();
    expect(routerSpy.navigate).toHaveBeenCalledWith(['/owners/ES']);
  });

  it('should unsubscribe in ngOnDestroy', () => {
    const unsubscribeSpy = jasmine.createSpy();
    component.sub = { unsubscribe: unsubscribeSpy } as any;

    component.ngOnDestroy();
    expect(unsubscribeSpy).toHaveBeenCalled();
  });
});
