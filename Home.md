import { ComponentFixture, TestBed } from '@angular/core/testing';
import { OwnersComponent } from './owners.component';
import { OwnersService } from './owners.service';
import { MatDialog } from '@angular/material/dialog';
import { of, Subject } from 'rxjs';
import { ActivatedRoute } from '@angular/router';
import { AuthService } from 'src/app/core/auth.service';
import { HttpClientTestingModule } from '@angular/common/http/testing';
import { NO_ERRORS_SCHEMA } from '@angular/core';

describe('OwnersComponent', () => {
  let component: OwnersComponent;
  let fixture: ComponentFixture<OwnersComponent>;
  let mockOwnersService: any;
  let mockDialog: any;
  let mockAuthService: any;

  beforeEach(async () => {
    mockOwnersService = {
      getOwners: jasmine.createSpy('getOwners').and.returnValue(of([])),
      countries$: new Subject(),
      marketplaces$: new Subject(),
      brands$: new Subject(),
      onOwnerChange: jasmine.createSpy('onOwnerChange'),
      onOwnerQueryParameterFinished: jasmine.createSpy('onOwnerQueryParameterFinished'),
      onCountryChanged: jasmine.createSpy('onCountryChanged'),
      onMarketplaceChanged: jasmine.createSpy('onMarketplaceChanged'),
      onBrandChanged: jasmine.createSpy('onBrandChanged')
    };

    mockDialog = {
      open: jasmine.createSpy('open')
    };

    mockAuthService = {
      isAdmin: () => false
    };

    await TestBed.configureTestingModule({
      declarations: [OwnersComponent],
      imports: [HttpClientTestingModule],
      providers: [
        { provide: OwnersService, useValue: mockOwnersService },
        { provide: MatDialog, useValue: mockDialog },
        { provide: ActivatedRoute, useValue: { queryParamMap: of(new Map()) } },
        { provide: AuthService, useValue: mockAuthService }
      ],
      schemas: [NO_ERRORS_SCHEMA]
    }).compileComponents();

    fixture = TestBed.createComponent(OwnersComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should handle load error and open dialog', () => {
    const error = { friendlyMessage: 'Error loading data' };
    component.onLoadError(error);
    expect(mockDialog.open).toHaveBeenCalledWith(jasmine.any(Function), {
      data: 'Error loading data'
    });
    expect(component.loading).toBeFalse();
    expect(component.loadingCountries).toBeFalse();
    expect(component.loadingMarketplaces).toBeFalse();
    expect(component.loadingBrands).toBeFalse();
  });

  it('should open dialog with given message', () => {
    component.openDialog('0', '0', 'Test message');
    expect(mockDialog.open).toHaveBeenCalledWith(jasmine.any(Function), {
      data: 'Test message'
    });
  });

  it('should assign brand and emit criteria if changed', () => {
    component.brand = 'oldBrand';
    const spy = spyOn(component, 'parentNewCriteriaEvent');
    component.assignBrand('newBrand');
    expect(component.brand).toBe('newBrand');
    expect(spy).toHaveBeenCalled();
  });

  it('should not emit if brand is the same', () => {
    component.brand = 'sameBrand';
    const spy = spyOn(component, 'parentNewCriteriaEvent');
    component.assignBrand('sameBrand');
    expect(spy).not.toHaveBeenCalled();
  });
});
