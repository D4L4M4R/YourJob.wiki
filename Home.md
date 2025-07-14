import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SettingsComponent } from './settings.component';
import { ReactiveFormsModule, FormGroup, FormControl } from '@angular/forms';

describe('SettingsComponent', () => {
  let component: SettingsComponent;
  let fixture: ComponentFixture<SettingsComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [SettingsComponent],
      imports: [ReactiveFormsModule]
    }).compileComponents();

    fixture = TestBed.createComponent(SettingsComponent);
    component = fixture.componentInstance;

    // Inicializa inputs requeridos
    component.i = 0;
    component.formGroup = new FormGroup({
      dummyField: new FormControl('')
    });

    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should emit the correct index when removeSetting is called', () => {
    spyOn(component.onSettingDeleted, 'next');
    component.removeSetting(2);
    expect(component.onSettingDeleted.next).toHaveBeenCalledWith(2);
  });
});
