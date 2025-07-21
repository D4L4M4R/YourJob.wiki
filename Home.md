import { ComponentFixture, TestBed } from '@angular/core/testing';
import { MatDialog } from '@angular/material/dialog';
import { of, throwError } from 'rxjs';
import { OwnerListComponent } from './owner-list.component';
import { OwnerService } from './owner.service';
import { OwnerModel } from '../model/ownerModel';

describe('OwnerListComponent logic', () => {
  let component: OwnerListComponent;
  let fixture: ComponentFixture<OwnerListComponent>;
  let ownerServiceSpy: jasmine.SpyObj<OwnerService>;

  beforeEach(async () => {
    const spy = jasmine.createSpyObj('OwnerService', ['getOwners', 'deleteOwner', 'deleteOwnerInfo']);
    await TestBed.configureTestingModule({
      declarations: [OwnerListComponent],
      providers: [
        { provide: OwnerService, useValue: spy },
        { provide: MatDialog, useValue: {} }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(OwnerListComponent);
    component = fixture.componentInstance;
    ownerServiceSpy = TestBed.inject(OwnerService) as jasmine.SpyObj<OwnerService>;
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should call getOwners on ngOnInit', () => {
    const owners = [{ countryCode: 'ES' }] as OwnerModel[];
    ownerServiceSpy.getOwners.and.returnValue(of(owners));
    component.ngOnInit();
    expect(ownerServiceSpy.getOwners).toHaveBeenCalled();
    expect(component.owners).toEqual(owners);
  });

  it('should unsubscribe all in ngOnDestroy', () => {
    const mockSub = jasmine.createSpyObj('Subscription', ['unsubscribe']);
    component.sub = mockSub;
    component.sub2 = mockSub;
    component.sub3 = mockSub;
    component.ngOnDestroy();
    expect(mockSub.unsubscribe).toHaveBeenCalledTimes(3);
  });

  it('should filter owners by countryCode', () => {
    component.owners = [
      { countryCode: 'ES' },
      { countryCode: 'FR' },
      { countryCode: 'DE' }
    ] as OwnerModel[];

    const result = component.performFilter('fr');
    expect(result.length).toBe(1);
    expect(result[0].countryCode).toBe('FR');
  });

  it('should update pageTitle on onRatingClicked', () => {
    component.onRatingClicked('Awesome!');
    expect(component.pageTitle).toContain('Awesome!');
  });

  it('should call deleteOwner and refresh list if confirmed', () => {
    spyOn(window, 'confirm').and.returnValue(true);
    ownerServiceSpy.deleteOwner.and.returnValue(of({}));
    ownerServiceSpy.getOwners.and.returnValue(of([]));

    component.deleteOwner('XX');
    expect(ownerServiceSpy.deleteOwner).toHaveBeenCalledWith('XX');
    expect(ownerServiceSpy.getOwners).toHaveBeenCalled();
  });

  it('should skip deleteOwner if code is empty', () => {
    const getSpy = spyOn(component, 'getOwners');
    component.deleteOwner('');
    expect(getSpy).toHaveBeenCalled();
    expect(ownerServiceSpy.deleteOwner).not.toHaveBeenCalled();
  });

  it('should call deleteOwnerInfo and refresh list if confirmed', () => {
    spyOn(window, 'confirm').and.returnValue(true);
    ownerServiceSpy.deleteOwnerInfo.and.returnValue(of({}));
    ownerServiceSpy.getOwners.and.returnValue(of([]));

    component.deleteOwnerInfo('XX');
    expect(ownerServiceSpy.deleteOwnerInfo).toHaveBeenCalledWith('XX');
    expect(ownerServiceSpy.getOwners).toHaveBeenCalled();
  });

  it('should skip deleteOwnerInfo if code is empty', () => {
    const getSpy = spyOn(component, 'getOwners');
    component.deleteOwnerInfo('');
    expect(getSpy).toHaveBeenCalled();
    expect(ownerServiceSpy.deleteOwnerInfo).not.toHaveBeenCalled();
  });
});
