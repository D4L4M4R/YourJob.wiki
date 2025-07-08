import { FormControl } from '@angular/forms';
import { yearValidator, timeValidator, dateValidator, yearOrYearRangeValidator } from './custom-validators'; // Ajusta el path si es necesario

describe('yearValidator', () => {
  const validator = yearValidator();

  it('should return null for valid year', () => {
    expect(validator(new FormControl('2000'))).toBeNull();
  });

  it('should return error for non-4-digit year', () => {
    expect(validator(new FormControl('20'))).toEqual({
      date: { valid: false, message: 'Year must be in format yyyy-MM-dd' }
    });
  });

  it('should return error for year < 1900', () => {
    expect(validator(new FormControl('1800'))).toEqual({
      date: { valid: false, message: 'Year must be greater than 1900 and less current one' }
    });
  });

  it('should return error for year > current', () => {
    const nextYear = new Date().getFullYear() + 1;
    expect(validator(new FormControl(nextYear.toString()))).toEqual({
      date: { valid: false, message: 'Year must be greater than 1900 and less current one' }
    });
  });
});

describe('timeValidator', () => {
  const validator = timeValidator();

  it('should return null for valid time format', () => {
    expect(validator(new FormControl('23:59:59'))).toBeNull();
    expect(validator(new FormControl('00:00:00'))).toBeNull();
  });

  it('should return error for invalid time', () => {
    expect(validator(new FormControl('24:00:00'))).toEqual({ invalidTimeFormat: true });
    expect(validator(new FormControl('12:60:00'))).toEqual({ invalidTimeFormat: true });
    expect(validator(new FormControl('12:00:60'))).toEqual({ invalidTimeFormat: true });
  });
});

describe('dateValidator', () => {
  const validator = dateValidator();

  it('should return null for valid date', () => {
    expect(validator(new FormControl('2020-12-31'))).toBeNull();
  });

  it('should return error for invalid format', () => {
    expect(validator(new FormControl('20201231'))).toEqual({
      date: { valid: false, message: 'yyyy-MM-dd' }
    });
  });

  it('should return error for year out of range', () => {
    const nextYear = new Date().getFullYear() + 1;
    expect(validator(new FormControl('1800-01-01'))).toEqual({
      date: { valid: false, message: 'Year must be greater than 1900 and less current one' }
    });
    expect(validator(new FormControl(`${nextYear}-01-01`))).toEqual({
      date: { valid: false, message: 'Year must be greater than 1900 and less current one' }
    });
  });

  it('should return error for invalid month or day', () => {
    expect(validator(new FormControl('2020-13-01'))).toEqual({
      date: { valid: false, message: 'Month must be correct' }
    });
    expect(validator(new FormControl('2020-02-30'))).toEqual({
      date: { valid: false, message: 'Day must be correct' }
    });
  });
});

describe('yearOrYearRangeValidator', () => {
  const validator = yearOrYearRangeValidator();

  it('should return null for valid year or range', () => {
    expect(validator(new FormControl('2020'))).toBeNull();
    expect(validator(new FormControl('2010-2020'))).toBeNull();
  });

  it('should return error for reversed range', () => {
    expect(validator(new FormControl('2020-2010'))).toEqual({
      dateOrRange: { valid: false, message: 'Second year cannot be earlier than first' }
    });
  });

  it('should return error for invalid format', () => {
    expect(validator(new FormControl('abcd'))).toEqual({
      dateOrRange: { valid: false, message: 'Invalid year or year range format' }
    });
  });
});
