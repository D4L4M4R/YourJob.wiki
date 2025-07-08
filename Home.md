import { ComponentFixture, TestBed } from '@angular/core/testing';
import { CountriesComponent } from './countries.component';
import { OwnersService } from '../owners.service';
import { Subject } from 'rxjs';
import { Country } from '../owner';

describe('CountriesComponent', () => {
  let component: CountriesComponent;
  let fixture: ComponentFixture<CountriesComponent>;
  let mockOwnersService: any;
  let countryChanged$: Subject<any>;

  beforeEach(() => {
    countryChanged$ = new Subject();
    mockOwnersService = {
      countryChangedAction$: countryChanged$
    };

    TestBed.configureTestingModule({
      declarations: [CountriesComponent],
      providers: [{ provide: OwnersService, useValue: mockOwnersService }]
    });

    fixture = TestBed.createComponent(CountriesComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should set countryId, countries and emit onCountryAssigned when data is received', () => {
    const spyEmit = spyOn(component.onCountryAssigned, 'next');
    const testData = {
      id: 'ES',
      countries: [{ id: 'ES', name: 'Spain' }] as Country[]
    };

    countryChanged$.next(testData);

    expect(component.countryId).toBe('ES');
    expect(component.countries).toEqual(testData.countries);
    expect(spyEmit).toHaveBeenCalledWith('ES');
  });
});
