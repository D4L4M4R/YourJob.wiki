import { ComponentFixture, TestBed } from '@angular/core/testing';
import { MenuOptionComponent } from './menu-option.component';
import { AuthService } from 'src/app/core/auth.service';
import { Router } from '@angular/router';
import { BreadcrumbService } from '../breadcrumb/breadcrumbService';
import { OptionMenu } from './option';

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
      component.optionMenu = { name: 'Test', policies: ['admin'] } as OptionMenu;

      expect(component.withPermission()).toBeFalse();
    });

    it('should return true if one policy is authorized', () => {
      mockAuthService.isAuthenticated.and.returnValue(true);
      mockAuthService.authorize.and.callFake(policy => policy === 'allowed');
      component.optionMenu = { name: 'Test', policies: ['forbidden', 'allowed', 'denied'] } as OptionMenu;

      expect(component.withPermission()).toBeTrue();
    });

    it('should return false if no policies are authorized', () => {
      mockAuthService.isAuthenticated.and.returnValue(true);
      mockAuthService.authorize.and.returnValue(false);
      component.optionMenu = { name: 'Test', policies: ['a', 'b', 'c'] } as OptionMenu;

      expect(component.withPermission()).toBeFalse();
    });

    it('should return false if no policies are defined', () => {
      mockAuthService.isAuthenticated.and.returnValue(true);
      component.optionMenu = { name: 'Test' } as OptionMenu;

      expect(component.withPermission()).toBeFalse();
    });
  });

  describe('ClearBreadCRumb', () => {
    it('should call breadcrumbService.onClear()', () => {
      component.ClearBreadCRumb('some/route');
      expect(mockBreadcrumbService.onClear).toHaveBeenCalled();
    });
  });
});
