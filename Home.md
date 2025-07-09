import { ComponentFixture, TestBed } from '@angular/core/testing';
import { MenuOptionComponent } from './menu-option.component';
import { AuthService } from 'src/app/core/auth.service';
import { BreadcrumbService } from '../breadcrumb/breadcrumbService';
import { Router } from '@angular/router';
import { OptionMenu } from './option';
import { PolicyTypes } from 'src/app/core/common';

describe('MenuOptionComponent', () => {
  let component: MenuOptionComponent;
  let fixture: ComponentFixture<MenuOptionComponent>;
  let mockAuthService: jasmine.SpyObj<AuthService>;
  let mockBreadcrumbService: jasmine.SpyObj<BreadcrumbService>;

  beforeEach(async () => {
    mockAuthService = jasmine.createSpyObj<AuthService>('AuthService', ['isAuthenticated', 'authorize']);
    mockBreadcrumbService = jasmine.createSpyObj<BreadcrumbService>('BreadcrumbService', ['onClear']);

    await TestBed.configureTestingModule({
      declarations: [MenuOptionComponent],
      providers: [
        { provide: AuthService, useValue: mockAuthService },
        { provide: BreadcrumbService, useValue: mockBreadcrumbService },
        { provide: Router, useValue: {} }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(MenuOptionComponent);
    component = fixture.componentInstance;
  });

  describe('withPermission', () => {
    it('should return false if not authenticated', () => {
      mockAuthService.isAuthenticated.and.returnValue(false);
      component.optionMenu = new OptionMenu([], 'Test', [PolicyTypes.ALDUser]);
      expect(component.withPermission()).toBeFalse();
    });

    it('should return true if one policy is authorized', () => {
      mockAuthService.isAuthenticated.and.returnValue(true);
      mockAuthService.authorize.and.callFake((policy: PolicyTypes) => policy === PolicyTypes.ALDFlex);
      component.optionMenu = new OptionMenu([], 'Test', [PolicyTypes.ALDUser, PolicyTypes.ALDFlex]);

      expect(component.withPermission()).toBeTrue();
    });

    it('should return false if no policies are authorized', () => {
      mockAuthService.isAuthenticated.and.returnValue(true);
      mockAuthService.authorize.and.returnValue(false);
      component.optionMenu = new OptionMenu([], 'Test', [PolicyTypes.ALDUser, PolicyTypes.ALDReports]);

      expect(component.withPermission()).toBeFalse();
    });

    it('should return false if no policies are defined', () => {
      mockAuthService.isAuthenticated.and.returnValue(true);
      component.optionMenu = new OptionMenu([], 'Test', []);

      expect(component.withPermission()).toBeFalse();
    });
  });

  describe('ClearBreadCRumb', () => {
    it('should call breadcrumbService.onClear()', () => {
      component.ClearBreadCRumb('/any-route');
      expect(mockBreadcrumbService.onClear).toHaveBeenCalled();
    });
  });
});
