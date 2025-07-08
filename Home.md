import { ComponentFixture, TestBed } from '@angular/core/testing';
import { DateControlComponent } from './date-control.component';
import { DatePipe } from '@angular/common';
import { ReactiveFormsModule, Validators } from '@angular/forms';
import { MAT_DATE_LOCALE } from '@angular/material/core';

describe('DateControlComponent', () => {
  let component: DateControlComponent;
  let fixture: ComponentFixture<DateControlComponent>;

  beforeEach(() => {
    TestBed.configureTestingModule({
      declarations: [DateControlComponent],
      imports: [ReactiveFormsModule],
      providers: [
        DatePipe,
        { provide: MAT_DATE_LOCALE, useValue: 'en-US' }
      ]
    });

    fixture = TestBed.createComponent(DateControlComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should format date string correctly', () => {
    const formatted = component['formatDateString']('2023-12-01');
    expect(formatted).toBe('2023-12-01');
  });

  it('should return null if formatDateString gets invalid input', () => {
    const formatted = component['formatDateString']('invalid-date');
    expect(formatted).toBeNull();
  });

  it('should set value on writeValue', () => {
    const spy = spyOn(component['form'].get('date')!, 'setValue');
    component.writeValue('2023-12-01');
    expect(spy).toHaveBeenCalledWith('2023-12-01');
  });

  it('should call onChange when valid date is added', () => {
    const spy = jasmine.createSpy();
    component.onChange = spy;
    const date = new Date(2023, 11, 1); // Month is 0-based
    component.addEvent('change', { value: date } as any);
    expect(spy).toHaveBeenCalledWith('2023-12-01');
  });

  it('should not call onChange when invalid date is added', () => {
    const spy = jasmine.createSpy();
    component.onChange = spy;
    component.form.get('date')?.setErrors({ invalid: true });
    component.addEvent('change', { value: new Date(2023, 11, 1) } as any);
    expect(spy).not.toHaveBeenCalled();
  });

  it('should call registerOnChange and registerOnTouched', () => {
    const changeFn = jasmine.createSpy();
    const touchedFn = jasmine.createSpy();

    component.registerOnChange(changeFn);
    component.registerOnTouched(touchedFn);

    expect(component.onChange).toBe(changeFn);
    expect(component.onTouched).toBe(touchedFn);
  });

  it('should enable and disable the form correctly', () => {
    component.setDisabledState!(true);
    expect(component.form.disabled).toBeTrue();

    component.setDisabledState!(false);
    expect(component.form.enabled).toBeTrue();
  });

  it('should validate with required true', () => {
    const mockControl = { validator: () => ({ required: true }) } as any;
    const result = component.validate(mockControl);
    expect(result).toBeNull(); // the internal form is valid on init
  });

  it('should validate with required false and invalid internal form', () => {
    component.form.get('date')?.setValue('invalid-date');
    const mockControl = { validator: () => ({}) } as any;
    const result = component.validate(mockControl);
    expect(result).toEqual({ invalidForm: { valid: false, message: 'Review format' } });
  });
});
