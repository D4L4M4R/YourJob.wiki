import { ComponentFixture, TestBed } from '@angular/core/testing';
import { MatDialogRef, MAT_DIALOG_DATA } from '@angular/material/dialog';
import ConfirmDialogSummaryComponent from './confirm-dialog-summary.component';

describe('ConfirmDialogSummaryComponent', () => {
  let component: ConfirmDialogSummaryComponent;
  let fixture: ComponentFixture<ConfirmDialogSummaryComponent>;
  let dialogRefSpy: jasmine.SpyObj<MatDialogRef<ConfirmDialogSummaryComponent>>;

  const mockSummary = {
    title: 'Test Summary',
    errors: {
      'Section A': ['Error 1', 'Error 2'],
      'Section B': ['Error 3']
    }
  };

  beforeEach(async () => {
    dialogRefSpy = jasmine.createSpyObj('MatDialogRef', ['close']);

    await TestBed.configureTestingModule({
      imports: [ConfirmDialogSummaryComponent],
      providers: [
        { provide: MatDialogRef, useValue: dialogRefSpy },
        { provide: MAT_DIALOG_DATA, useValue: mockSummary }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(ConfirmDialogSummaryComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create the component', () => {
    expect(component).toBeTruthy();
  });

  it('should inject the summary data', () => {
    expect(component.data).toEqual(mockSummary);
  });

  it('getKeysDictionary should return object keys', () => {
    const result = component.getKeysDictionary(mockSummary.errors);
    expect(result).toEqual(['Section A', 'Section B']);
  });

  it('should have predefined errors array', () => {
    expect(component.errors).toEqual(['Hola', 'hola2']);
  });
});
