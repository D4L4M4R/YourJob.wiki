import { ComponentFixture, TestBed, fakeAsync, tick } from '@angular/core/testing';
import { CarMarketplaceComponent } from './carMarketplace.component';
import { MatDialog } from '@angular/material/dialog';
import { of, throwError } from 'rxjs';
import { CarMarketplaceService } from './carMarketplace.service';
import { PartnersService } from 'src/app/partners/partners.service';
import { OwnersService } from '../owners/owners.service';
import { Marketplace } from '../owners/owner';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';

describe('CarMarketplaceComponent', () => {
  let component: CarMarketplaceComponent;
  let fixture: ComponentFixture<CarMarketplaceComponent>;
  let mockDialog: jasmine.SpyObj<MatDialog>;
  let mockCarMarketplaceService: jasmine.SpyObj<CarMarketplaceService>;
  let mockOwnerService: jasmine.SpyObj<OwnersService>;

  const mockMarketplaces: Marketplace[] = [
    new Marketplace('ES', 'Amazon ES', 'ES'),
    new Marketplace('FR', 'Amazon FR', 'FR')
  ];

  beforeEach(async () => {
    mockDialog = jasmine.createSpyObj('MatDialog', ['open']);
    mockCarMarketplaceService = jasmine.createSpyObj('CarMarketplaceService', ['GetCarmarketplacesList', 'MapCombo']);
    mockOwnerService = jasmine.createSpyObj('OwnersService', ['onMarketplaceChanged']);

    await TestBed.configureTestingModule({
      declarations: [CarMarketplaceComponent],
      providers: [
        { provide: MatDialog, useValue: mockDialog },
        { provide: CarMarketplaceService, useValue: mockCarMarketplaceService },
        { provide: PartnersService, useValue: {} },
        { provide: OwnersService, useValue: mockOwnerService }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(CarMarketplaceComponent);
    component = fixture.componentInstance;
  });

  it('should create component', () => {
    expect(component).toBeTruthy();
  });

  it('should call getCarmarketplacesList on init', fakeAsync(() => {
    const response = of(mockMarketplaces);
    mockCarMarketplaceService.GetCarmarketplacesList.and.returnValue(response);

    fixture.detectChanges(); // triggers ngOnInit
    tick(1000);

    expect(mockCarMarketplaceService.GetCarmarketplacesList).toHaveBeenCalled();
    expect(component.carMarketplaces.length).toBe(2);
    expect(mockOwnerService.onMarketplaceChanged).toHaveBeenCalled();
  }));

  it('should populate carMarketplaces on getCarmarketplacesList success', fakeAsync(() => {
    mockCarMarketplaceService.GetCarmarketplacesList.and.returnValue(of(mockMarketplaces));

    component.getCarmarketplacesList();
    tick(1000);

    expect(component.carMarketplaces).toEqual(mockMarketplaces);
    expect(component.loading).toBeFalse();
    expect(mockOwnerService.onMarketplaceChanged).toHaveBeenCalledWith('', mockMarketplaces);
  }));

  it('should handle error in getCarmarketplacesList', fakeAsync(() => {
    const error: EntityTrackerError = { friendlyMessage: 'Error de carga' } as any;
    mockCarMarketplaceService.GetCarmarketplacesList.and.returnValue(throwError(() => error));

    component.getCarmarketplacesList();
    tick(1000);

    expect(component.loading).toBeFalse();
    expect(mockDialog.open).toHaveBeenCalled();
  }));

  it('should call MapCombo and update marketplaces on getMarketplaces', () => {
    component.carmarketplaceId = 'Amazon$Amz';
    mockCarMarketplaceService.MapCombo.and.returnValue(of(mockMarketplaces));

    component.getMarketplaces();

    expect(mockCarMarketplaceService.MapCombo).toHaveBeenCalledWith('Amz');
    expect(component.marketplaces).toEqual(mockMarketplaces);
    expect(mockOwnerService.onMarketplaceChanged).toHaveBeenCalledWith('', mockMarketplaces);
  });

  it('should emit onDataPopulated when assignMarketplace is called', () => {
    spyOn(component.onDataPopulated, 'emit');

    component.assignMarketplace('FR');

    expect(component.marketplaceId).toBe('FR');
    expect(component.onDataPopulated.emit).toHaveBeenCalledWith({
      carmarketplaceId: '',
      marketplaceId: 'FR'
    });
  });

  it('should call getMarketplaces and emit event on change when showMarketplaces is true', () => {
    component.showMarketplaces = true;
    spyOn(component, 'getMarketplaces');
    spyOn(component, 'parentNewCriteriaEvent');

    component.onChange({} as Event);

    expect(component.getMarketplaces).toHaveBeenCalled();
    expect(component.parentNewCriteriaEvent).toHaveBeenCalled();
  });

  it('should only emit event on change when showMarketplaces is false', () => {
    component.showMarketplaces = false;
    spyOn(component, 'getMarketplaces');
    spyOn(component, 'parentNewCriteriaEvent');

    component.onChange({} as Event);

    expect(component.getMarketplaces).not.toHaveBeenCalled();
    expect(component.parentNewCriteriaEvent).toHaveBeenCalled();
  });

  it('should unsubscribe from subscriptions in ngOnDestroy', () => {
    const sub1 = jasmine.createSpyObj('Subscription', ['unsubscribe']);
    const sub2 = jasmine.createSpyObj('Subscription', ['unsubscribe']);

    component['sub'] = sub1;
    component['subMarketplaces'] = sub2;

    component.ngOnDestroy();

    expect(sub1.unsubscribe).toHaveBeenCalled();
    expect(sub2.unsubscribe).toHaveBeenCalled();
  });
});
