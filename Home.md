Ahora este control:


import { DatePipe } from '@angular/common';
import { Component, Inject, Input, LOCALE_ID, OnInit, forwardRef } from '@angular/core';
import { ControlValueAccessor, FormGroup, FormBuilder, Validators, AbstractControl, ValidationErrors, NG_VALIDATORS, NG_VALUE_ACCESSOR, Validator, FormControl } from '@angular/forms';
import { MAT_MOMENT_DATE_ADAPTER_OPTIONS, MomentDateAdapter } from '@angular/material-moment-adapter';
import { DateAdapter, MAT_DATE_FORMATS, MAT_DATE_LOCALE } from '@angular/material/core';
import { MatDatepickerInputEvent } from '@angular/material/datepicker';
import { MY_DATE_FORMATS } from 'src/app/shared/MY_DATE_FORMATS';
import { dateValidator } from 'src/app/shared/validators/date-validator';

@Component({
  selector: 'pm-date-control',
  templateUrl: './date-control.component.html',
  styleUrls: ['./date-control.component.css'],
  providers: [
    {
      provide: NG_VALUE_ACCESSOR,
      useExisting: forwardRef(() => DateControlComponent), multi: true
    },
    {
      provide: NG_VALIDATORS,
      useExisting: forwardRef(() => DateControlComponent), multi: true
    },
    {
      provide : MAT_DATE_FORMATS,
      useValue: MY_DATE_FORMATS
    },
    {
      provide: DateAdapter,
      useClass: MomentDateAdapter,
      deps: [MAT_DATE_LOCALE, MAT_MOMENT_DATE_ADAPTER_OPTIONS],
    },
  ]
})
export class DateControlComponent implements ControlValueAccessor, OnInit {
  @Input() label: string = 'tag_control';
  @Input() toolTip: string = 'tag_control';
  form!: FormGroup;
  constructor(private fb: FormBuilder, private datePipe: DatePipe, @Inject(LOCALE_ID) public locale: string) {
  }
  ngOnInit(): void {
    this.form = this.fb.group(
      {
        date: ['', [dateValidator()]]
      }
    )

  }
  validate(control: AbstractControl<any, any>): ValidationErrors | null {
    //Using parent required specification
    const parentRequired = control?.validator?.({} as AbstractControl)?.['required'];
    if (parentRequired) {
      this.form.get('date')?.setValidators([Validators.required, dateValidator()]);
    }
    else {
      this.form.get('date')?.setValidators(dateValidator());
    }
    this.form.get('date')?.updateValueAndValidity();
    return this.form.valid ? null : { invalidForm: { valid: false, message: 'Review format' } };
  }
  protected formatDateString(dateString: string | undefined): string | null {
    if (dateString) {
      try {
      const date = new Date(dateString);
      let transformed = this.datePipe.transform(date, 'yyyy-MM-dd', undefined, this.locale);
      return transformed;
      } catch (error) { }
    }
    return null;
  }
  onChange = (value: string) => { };
  onTouched = (value: string) => { };

  writeValue(value: any): void {
    if (value) {
      this.form.get('date')?.setValue(this.formatDateString(value));
    }
  }
  registerOnChange(fn: any): void {
    this.onChange = fn;
  }
  registerOnTouched(fn: any): void {
    this.onTouched = fn;
  }
  addEvent(type: string, event: MatDatepickerInputEvent<Date>) {
    try {
      let transformed = this.datePipe.transform(event.value, 'yyyy-MM-dd', undefined, this.locale);
      console.log(transformed);
      this.form.get('date')?.setValue(transformed);
      if (this.form.valid && transformed)
        this.onChange(transformed);
    } catch (error) { }
  }
  // onInputChange(event: any): void {
  //   let value = event.target.value;
  //   try {
  //     let transformed = this.datePipe.transform(value, 'yyyy-MM-dd', undefined, this.locale);
  //     this.form.get('date')?.setValue(transformed);
  //     if (this.form.valid)
  //       this.onChange(value);
  //   } catch (error) { }
  // }
  setDisabledState?(isDisabled: boolean): void {
    isDisabled ? this.form.disable() : this.form.enable;
  }
  //End of implementations
  private onTouchCallback: () => void = () => { console.log('on touched') };

}


Tengo esto:

import { ComponentFixture, TestBed } from '@angular/core/testing';

import { DateControlComponent } from './date-control.component';
import { DatePipe } from '@angular/common';

describe('DateControlComponent', () => {
  let component: DateControlComponent;
  let fixture: ComponentFixture<DateControlComponent>;

  beforeEach(() => {
    TestBed.configureTestingModule({
      declarations: [DateControlComponent],
      providers:[DatePipe]
    });
    fixture = TestBed.createComponent(DateControlComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});
