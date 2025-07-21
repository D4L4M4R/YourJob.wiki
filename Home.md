import { TestBed } from '@angular/core/testing';
import { Router, ActivatedRouteSnapshot, RouterStateSnapshot } from '@angular/router';
import { OwnerGuard } from './owner.guard';
import { OwnersComponent } from './owners.component';
import { of } from 'rxjs';

describe('OwnerGuard', () => {
  let guard: OwnerGuard;
  let mockRouter: jasmine.SpyObj<Router>;

  beforeEach(() => {
    mockRouter = jasmine.createSpyObj('Router', ['navigate']);

    TestBed.configureTestingModule({
      providers: [
        OwnerGuard,
        { provide: Router, useValue: mockRouter }
      ]
    });

    guard = TestBed.inject(OwnerGuard);
  });

  describe('canDeactivate', () => {
    it('should return true if component is not dirty', () => {
      const component = {
        isDirty: false,
        owner: { countryModelName: 'Test Owner' }
      } as OwnersComponent;

      expect(guard.canDeactivate(component, {} as any, {} as any)).toBeTrue();
    });

    it('should prompt confirmation if component is dirty', () => {
      spyOn(window, 'confirm').and.returnValue(true);

      const component = {
        isDirty: true,
        owner: { countryModelName: 'Test Owner' }
      } as OwnersComponent;

      const result = guard.canDeactivate(component, {} as any, {} as any);
      expect(window.confirm).toHaveBeenCalledWith('Navigate away and lose all changes to Test Owner?');
      expect(result).toBeTrue();
    });
  });

  describe('canActivate', () => {
    function createSnapshot(code: string | null, path: string): ActivatedRouteSnapshot {
      return {
        paramMap: {
          get: (key: string) => code
        },
        url: [{ path }]
      } as unknown as ActivatedRouteSnapshot;
    }

    const dummyState = {} as RouterStateSnapshot;

    it('should return true for valid code and not editing', () => {
      const route = createSnapshot('123', 'details');
      const result = guard.canActivate(route, dummyState);
      expect(result).toBeTrue();
    });

    it('should return true for valid code and editing', () => {
      const route = createSnapshot('123', 'edit');
      const result = guard.canActivate(route, dummyState);
      expect(result).toBeTrue();
    });

    it('should redirect and return false if code is undefined', () => {
      spyOn(window, 'alert');
      const route = createSnapshot(undefined, 'edit');

      const result = guard.canActivate(route, dummyState);
      expect(window.alert).toHaveBeenCalledWith('Invalid owner code undefined');
      expect(mockRouter.navigate).toHaveBeenCalledWith(['/owners']);
      expect(result).toBeFalse();
    });

    it('should redirect and return false if code is empty and not editing', () => {
      spyOn(window, 'alert');
      const route = createSnapshot('', 'view');

      const result = guard.canActivate(route, dummyState);
      expect(window.alert).toHaveBeenCalledWith('Invalid owner code ');
      expect(mockRouter.navigate).toHaveBeenCalledWith(['/owners']);
      expect(result).toBeFalse();
    });

    it('should redirect and return false if code is 0 and not editing', () => {
      spyOn(window, 'alert');
      const route = createSnapshot('0', 'details');

      const result = guard.canActivate(route, dummyState);
      expect(window.alert).toHaveBeenCalledWith('Invalid owner code 0');
      expect(mockRouter.navigate).toHaveBeenCalledWith(['/owners']);
      expect(result).toBeFalse();
    });
  });
});
