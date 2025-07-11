import { ComponentFixture, TestBed } from '@angular/core/testing';
import { LanguageResourceComponent } from './language.component';
import { ReactiveFormsModule, FormGroup, FormControl } from '@angular/forms';

describe('LanguageResourceComponent', () => {
  let component: LanguageResourceComponent;
  let fixture: ComponentFixture<LanguageResourceComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [LanguageResourceComponent],
      imports: [ReactiveFormsModule]
    }).compileComponents();

    fixture = TestBed.createComponent(LanguageResourceComponent);
    component = fixture.componentInstance;

    // Asigna un formGroup mínimo para evitar errores
    component.formGroup = new FormGroup({
      language: new FormControl('en'),
      value: new FormControl('Hello')
    });

    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should emit onLanguageDeleted with index when removeLanguage is called', () => {
    spyOn(component.onLanguageDeleted, 'next');

    component.removeLanguage(1);

    expect(component.onLanguageDeleted.next).toHaveBeenCalledWith(1);
  });
});
