import { ComponentFixture, TestBed } from '@angular/core/testing';
import { CarMarketplaceComponent } from './carMarketplace.component';
import { CarMarketplaceService } from './carMarketplace.service';
import { PartnersService } from 'src/app/partners/partners.service';
import { OwnersService } from '../owners/owners.service';
import { MatDialog, MatDialogModule } from '@angular/material/dialog';
import { of, throwError } from 'rxjs';
import { Marketplace } from '../owners/owner';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { NO_ERRORS_SCHEMA } from '@angular/core';

describe('CarMarketplaceComponent', () => {
  let component: CarMarketplaceComponent;
  let fixture: ComponentFixture<CarMarketplaceComponent>;
  let mockService: jasmine.SpyObj<CarMarketplaceService>;
  let mockDialog: jasmine.SpyObj<MatDialog>;
  let mockPartners: jasmine.SpyObj<PartnersService>;
  let mockOwnersService: jasmine.SpyObj<OwnersService>;

  const MARKETPLACES: Marketplace[] = [
    new Marketplace('ES', 'SPAIN MK', 'ES'),
    new Marketplace('ES', 'FRANCE MK', 'FR'),
    new Marketplace('ES', 'GERMANY MK', 'DE')
  ];

  beforeEach(async () => {
    mockService = jasmine.createSpyObj('CarMarketplaceService', ['GetCarmarketplacesList', 'MapCombo']);
    mockDialog = jasmine.createSpyObj('MatDialog', ['open']);
    mockPartners = jasmine.createSpyObj('PartnersService', []);
    mockOwnersService = jasmine.createSpyObj('OwnersService', ['onMarketplaceChanged']);

    await TestBed.configureTestingModule({
      declarations: [CarMarketplaceComponent],
      imports: [MatDialogModule],
      providers: [
        { provide: CarMarketplaceService, useValue: mockService },
        { provide: MatDialog, useValue: mockDialog },
        { provide: PartnersService, useValue: mockPartners },
        { provide: OwnersService, useValue: mockOwnersService },
      ],
      schemas: [NO_ERRORS_SCHEMA]
    }).compileComponents();

    fixture = TestBed.createComponent(CarMarketplaceComponent);
    component = fixture.componentInstance;
  });

  it('should create component', () => {
    expect(component).toBeTruthy();
  });

  it('should call getCarmarketplacesList on init', () => {
    spyOn(component, 'getCarmarketplacesList');
    component.ngOnInit();
    expect(component.getCarmarketplacesList).toHaveBeenCalled();
  });

  it('should populate carMarketplaces on getCarmarketplacesList success', () => {
    mockService.GetCarmarketplacesList.and.returnValue(of(MARKETPLACES));

    component.getCarmarketplacesList();

    expect(mockService.GetCarmarketplacesList).toHaveBeenCalled();
    setTimeout(() => {
      expect(component.carMarketplaces).toEqual(MARKETPLACES);
      expect(mockOwnersService.onMarketplaceChanged).toHaveBeenCalledWith('', []);
    }, 1000);
  });

  it('should handle error in getCarmarketplacesList', () => {
    const error: EntityTrackerError = { friendlyMessage: 'Error!', message: '', name: '' };
    mockService.GetCarmarketplacesList.and.returnValue(throwError(() => error));

    component.getCarmarketplacesList();

    setTimeout(() => {
      expect(component.loading).toBeFalse();
      expect(mockDialog.open).toHaveBeenCalled();
    }, 1000);
  });

  it('should call MapCombo and update marketplaces on getMarketplaces', () => {
    component.carmarketplaceId = '1$Amz';
    mockService.MapCombo.and.returnValue(of(MARKETPLACES));

    component.getMarketplaces();

    expect(mockService.MapCombo).toHaveBeenCalledWith('Amz');
    expect(component.marketplaces).toEqual(MARKETPLACES);
    expect(mockOwnersService.onMarketplaceChanged).toHaveBeenCalledWith('', MARKETPLACES);
  });

  it('should emit onDataPopulated when assignMarketplace is called', () => {
    spyOn(component.onDataPopulated, 'next');
    component.assignMarketplace('ES');

    expect(component.marketplaceId).toBe('ES');
    expect(component.onDataPopulated.next).toHaveBeenCalledWith({
      carmarketplaceId: '',
      marketplaceId: 'ES'
    });
  });

  it('should call getMarketplaces and emit event on change when showMarketplaces is true', () => {
    component.showMarketplaces = true;
    spyOn(component, 'getMarketplaces');
    spyOn(component, 'parentNewCriteriaEvent');

    component.onChange(new Event('change'));

    expect(component.getMarketplaces).toHaveBeenCalled();
    expect(component.parentNewCriteriaEvent).toHaveBeenCalled();
  });

  it('should only emit event on change when showMarketplaces is false', () => {
    component.showMarketplaces = false;
    spyOn(component, 'getMarketplaces');
    spyOn(component, 'parentNewCriteriaEvent');

    component.onChange(new Event('change'));

    expect(component.getMarketplaces).not.toHaveBeenCalled();
    expect(component.parentNewCriteriaEvent).toHaveBeenCalled();
  });

  it('should unsubscribe from subscriptions in ngOnDestroy', () => {
    const sub1 = jasmine.createSpyObj('Subscription', ['unsubscribe']);
    const sub2 = jasmine.createSpyObj('Subscription', ['unsubscribe']);
    component.sub = sub1;
    component.subMarketplaces = sub2;

    component.ngOnDestroy();

    expect(sub1.unsubscribe).toHaveBeenCalled();
    expect(sub2.unsubscribe).toHaveBeenCalled();
  });
});
