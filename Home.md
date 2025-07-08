import { ComponentFixture, TestBed } from '@angular/core/testing';
import { ConfirmDialogSimplyComponent } from './confirm-dialog-simply.component';
import { MatDialogRef, MAT_DIALOG_DATA } from '@angular/material/dialog';

describe('ConfirmDialogSimplyComponent', () => {
  let component: ConfirmDialogSimplyComponent;
  let fixture: ComponentFixture<ConfirmDialogSimplyComponent>;
  let dialogRefSpy: jasmine.SpyObj<MatDialogRef<ConfirmDialogSimplyComponent>>;

  beforeEach(() => {
    dialogRefSpy = jasmine.createSpyObj('MatDialogRef', ['close']);

    TestBed.configureTestingModule({
      imports: [ConfirmDialogSimplyComponent],
      providers: [
        { provide: MatDialogRef, useValue: dialogRefSpy },
        { provide: MAT_DIALOG_DATA, useValue: {} }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(ConfirmDialogSimplyComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should close with false when onNoClick is called', () => {
    component.onNoClick();
    expect(dialogRefSpy.close).toHaveBeenCalledWith(false);
  });

  it('should close with true when onYesClick is called', () => {
    component.onYesClick();
    expect(dialogRefSpy.close).toHaveBeenCalledWith(true);
  });

  it('should set textButtonAccept from data if provided', () => {
    const fixtureWithText = TestBed.createComponent(ConfirmDialogSimplyComponent);
    const comp = fixtureWithText.componentInstance;
    comp.data = { textButtonAccept: 'Discard Changes' };
    comp.ngOnInit?.(); // optional if you use ngOnInit
    expect(comp.textButtonAccept).toBe('Discard Changes');
  });
});
