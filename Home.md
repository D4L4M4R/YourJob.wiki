import { FormBuilder } from '@angular/forms';
import { Router } from '@angular/router';
import { MatDialog } from '@angular/material/dialog';
import { of } from 'rxjs';
import { OwnersComponent } from './owners.component';
import { OwnerService } from './owner.service';
import { OwnerModel } from '../model/ownerModel';
import { ComponentFixture, TestBed } from '@angular/core/testing';

describe('OwnersComponent logic', () => {
  let component: OwnersComponent;
  let fixture: ComponentFixture<OwnersComponent>;
  let mockOwnerService: jasmine.SpyObj<OwnerService>;
  let mockRouter: jasmine.SpyObj<Router>;

  beforeEach(async () => {
    mockOwnerService = jasmine.createSpyObj('OwnerService', ['getOwner', 'saveOwner', 'updateOwner']);
    mockRouter = jasmine.createSpyObj('Router', ['navigate']);

    await TestBed.configureTestingModule({
      declarations: [OwnersComponent],
      providers: [
        FormBuilder,
        { provide: OwnerService, useValue: mockOwnerService },
        { provide: Router, useValue: mockRouter },
        { provide: MatDialog, useValue: { open: () => ({ afterClosed: () => of(true) }) } }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(OwnersComponent);
    component = fixture.componentInstance;
    component.ngOnInit();
    fixture.detectChanges();
  });

  it('should get and display owner on getOwner', () => {
    const owner: OwnerModel = { Id: 1, countryCode: 'ES', countryModelName: 'Spain', locale: 'es', tenant: 'abc', subscription: 'test', customAttributesKeys: 'one,two', lightCancellation: false };
    mockOwnerService.getOwner.and.returnValue(of(owner));
    component.getOwner('ES');
    expect(mockOwnerService.getOwner).toHaveBeenCalledWith('ES');
  });

  it('should reset form and set title on displayOwner', () => {
    const owner = new OwnerModel(1, 'ES', 'Spain', 'es', 'abc', 'sub', 'attr1,attr2', true);
    component.displayOwner(owner);
    expect(component.pageTitle).toContain('Edit Owner');
    expect(component.ownersForm.value.countryModelName).toBe('Spain');
  });

  it('should call saveOwner if owner is new', () => {
    const newOwner = new OwnerModel(0, 'ES', 'Spain', 'es', 'abc', 'sub', '', false);
    component.owner = undefined;
    component.ownersForm.patchValue(newOwner);
    mockOwnerService.saveOwner.and.returnValue(of(newOwner));
    spyOn(component as any, 'onSaveComplete');
    component.onSubmit();
    expect(mockOwnerService.saveOwner).toHaveBeenCalled();
  });

  it('should call updateOwner if owner exists', () => {
    const existingOwner = new OwnerModel(1, 'ES', 'Spain', 'es', 'abc', 'sub', '', false);
    component.owner = existingOwner;
    component.ownersForm.patchValue(existingOwner);
    mockOwnerService.updateOwner.and.returnValue(of(existingOwner));
    spyOn(component as any, 'onSaveComplete');
    component.onSubmit();
    expect(mockOwnerService.updateOwner).toHaveBeenCalled();
  });

  it('should add a custom attribute key if not duplicate', () => {
    const event = { value: 'key1', chipInput: { clear: () => {} } } as any;
    component.ownersForm.patchValue({ customAttributesKeys: '' });
    component.onAddCA(event);
    expect(component.ownersForm.value.customAttributesKeys).toContain('key1');
  });

  it('should remove a custom attribute key by index', () => {
    component.ownersForm.patchValue({ customAttributesKeys: 'one,two,three' });
    component.updateArray();
    component.onRemoveCA(1);
    expect(component.ownersForm.value.customAttributesKeys).toBe('one,three');
  });

  it('should split custom attributes string correctly', () => {
    const result = component.splitCustomAttributes('one,,two');
    expect(result).toEqual(['one', 'two']);
  });

  it('should call router.navigate on onSaveComplete', () => {
    const owner = new OwnerModel(1, 'ES', 'Spain', 'es', 'abc', 'sub', '', false);
    component.owner = owner;
    component.onSaveComplete(owner);
    expect(mockRouter.navigate).toHaveBeenCalledWith(['/owners']);
  });

  it('should unsubscribe all in ngOnDestroy', () => {
    component.sub = { unsubscribe: jasmine.createSpy() } as any;
    component.sub2 = { unsubscribe: jasmine.createSpy() } as any;
    component.sub3 = { unsubscribe: jasmine.createSpy() } as any;
    component.sub4 = { unsubscribe: jasmine.createSpy() } as any;
    component.ngOnDestroy();
    expect(component.sub!.unsubscribe).toHaveBeenCalled();
    expect(component.sub2!.unsubscribe).toHaveBeenCalled();
    expect(component.sub3!.unsubscribe).toHaveBeenCalled();
    expect(component.sub4!.unsubscribe).toHaveBeenCalled();
  });
});
