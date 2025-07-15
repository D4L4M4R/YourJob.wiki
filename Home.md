import { ComponentFixture, TestBed } from '@angular/core/testing';
import { of } from 'rxjs';
import { ActivatedRoute } from '@angular/router';
import { MatDialogModule } from '@angular/material/dialog';
import { HttpHeaders, HttpResponse } from '@angular/common/http';
import { CountryDelegationComponent } from './countryDelegation.component';
import { CountryDelegationService } from './countryDelegation.service';
import { CountryDelegation } from './countryDelegation';

describe('CountryDelegationComponent', () => {
  let component: CountryDelegationComponent;
  let fixture: ComponentFixture<CountryDelegationComponent>;
  let mockService: jasmine.SpyObj<CountryDelegationService>;

  beforeEach(async () => {
    mockService = jasmine.createSpyObj('CountryDelegationService', ['getAllCountryDelegation', 'deleteCountryDelegation']);

    await TestBed.configureTestingModule({
      declarations: [CountryDelegationComponent],
      imports: [MatDialogModule],
      providers: [
        { provide: CountryDelegationService, useValue: mockService },
        {
          provide: ActivatedRoute,
          useValue: {
            parent: {
              data: of({
                ownerDataResolver: {
                  owner: { countryCode: 'ES' }
                }
              })
            }
          }
        }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(CountryDelegationComponent);
    component = fixture.componentInstance;
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should call getData on init with correct ownerCode', () => {
    const delegation: CountryDelegation = {
      id: 1, countrySource: 'ES', awsAccessKeyId: 'abc', countryTarget: '', marketplaceCode: ''
    };

    const response = new HttpResponse({
      body: [delegation],
      headers: new HttpHeaders({ 'X-Pagination': JSON.stringify({ pageSize: 10, totalPages: 1, totalCount: 1 }) })
    });

    mockService.getAllCountryDelegation.and.returnValue(of(response));

    fixture.detectChanges(); // triggers ngOnInit

    expect(mockService.getAllCountryDelegation).toHaveBeenCalledWith('ES');
    expect(component.filteredCountryDelegations.length).toBe(1);
    expect(component.paginatedInfo?.totalCount).toBe(1);
  });

  it('should filter countryDelegations by awsAccessKeyId', () => {
    const delegations = [
      { awsAccessKeyId: 'KeyOne' },
      { awsAccessKeyId: 'OtherKey' },
      { awsAccessKeyId: 'AnotherOne' }
    ] as CountryDelegation[];

    component.countryDelegations = delegations;

    component.listFilter = 'key';

    expect(component.filteredCountryDelegations.length).toBe(2);
  });

  it('should delete country delegation if confirmed', () => {
    spyOn(window, 'confirm').and.returnValue(true);
    spyOn(component, 'getData');
    spyOn(component as any, 'openDialog');

    component.ownerCode = 'ES';
    mockService.deleteCountryDelegation.and.returnValue(of({}));

    component.deleteCountryDelegation(5);

    expect(mockService.deleteCountryDelegation).toHaveBeenCalledWith('ES', 5);
    expect(component.getData).toHaveBeenCalled();
    expect((component as any).openDialog).toHaveBeenCalledWith('Country delegation 5 deleted correctly');
  });

  it('should not delete if confirmation is cancelled', () => {
    spyOn(window, 'confirm').and.returnValue(false);
    component.ownerCode = 'ES';
    component.deleteCountryDelegation(5);
    expect(mockService.deleteCountryDelegation).not.toHaveBeenCalled();
  });

  it('should call getData instead of delete if id is invalid', () => {
    spyOn(component, 'getData');
    component.ownerCode = 'ES';
    component.deleteCountryDelegation(undefined);
    expect(component.getData).toHaveBeenCalled();
  });
});
