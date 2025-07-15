import { ComponentFixture, TestBed } from '@angular/core/testing';
import { CountryDelegationDetailComponent } from './countryDelegation-detail.component';
import { CountryDelegationService } from './countryDelegation.service';
import { ActivatedRoute, Router } from '@angular/router';
import { MatDialog, MatDialogModule } from '@angular/material/dialog';
import { of, throwError } from 'rxjs';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';

describe('CountryDelegationDetailComponent', () => {
  let component: CountryDelegationDetailComponent;
  let fixture: ComponentFixture<CountryDelegationDetailComponent>;
  let mockService: jasmine.SpyObj<CountryDelegationService>;
  let mockRouter: jasmine.SpyObj<Router>;
  let mockDialog: jasmine.SpyObj<MatDialog>;

  beforeEach(async () => {
    mockService = jasmine.createSpyObj('CountryDelegationService', ['getOneCountryDelegation']);
    mockRouter = jasmine.createSpyObj('Router', ['navigate']);
    mockDialog = jasmine.createSpyObj('MatDialog', ['open']);

    await TestBed.configureTestingModule({
      declarations: [CountryDelegationDetailComponent],
      imports: [MatDialogModule],
      providers: [
        { provide: CountryDelegationService, useValue: mockService },
        { provide: Router, useValue: mockRouter },
        {
          provide: ActivatedRoute,
          useValue: {
            snapshot: {
              paramMap: {
                get: (key: string) => '123'
              }
            },
            parent: {
              data: of({ ownerDataResolver: { owner: { countryCode: 'ES' } } })
            }
          }
        },
        { provide: MatDialog, useValue: mockDialog }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(CountryDelegationDetailComponent);
    component = fixture.componentInstance;
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should load country delegation on init', () => {
    const mockData = { id: 123, marketplaceDelegationName: 'Amazon' };
    mockService.getOneCountryDelegation.and.returnValue(of(mockData));

    fixture.detectChanges(); // triggers ngOnInit

    expect(component.ownerCode).toBe('ES');
    expect(mockService.getOneCountryDelegation).toHaveBeenCalledWith('ES', '123');
    expect(component.countryDelegation).toEqual(mockData);
  });

  it('should show error dialog on getOneCountryDelegation failure', () => {
    const error = { friendlyMessage: 'Error loading data' } as EntityTrackerError;
    mockService.getOneCountryDelegation.and.returnValue(throwError(() => error));

    fixture.detectChanges(); // triggers ngOnInit

    expect(mockDialog.open).toHaveBeenCalled();
  });

  it('should navigate back on onBack()', () => {
    component.ownerCode = 'ES';
    component.onBack();
    expect(mockRouter.navigate).toHaveBeenCalledWith(['/owners/', 'ES', 'countryDelegations']);
  });

  it('should navigate to emails on onNavigateToEmails()', () => {
    component.ownerCode = 'ES';
    component.countryDelegationId = '123';
    component.countryDelegation = { marketplaceDelegationName: 'AMZ' } as any;

    component.onNavigateToEmails();

    expect(mockRouter.navigate).toHaveBeenCalledWith(
      ['/owners/', 'ES', 'countryDelegationsEmail', '123'],
      { queryParams: { cdName: 'AMZ' } }
    );
  });
});
