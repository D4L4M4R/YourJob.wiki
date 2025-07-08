import { FormControl } from '@angular/forms';
import { decimalValidator } from './decimal-validator'; // ruta real según tu proyecto

describe('decimalValidator (integer = true)', () => {
  const validator = decimalValidator(true);

  it('should return null for valid integers', () => {
    expect(validator(new FormControl('123'))).toBeNull();
    expect(validator(new FormControl('0'))).toBeNull();
  });

  it('should return error for values with decimals', () => {
    const result = validator(new FormControl('123.45'));
    expect(result).toEqual({
      decimal: { valid: false, message: 'Value with no decimal places' }
    });
  });

  it('should return error for non-numeric values', () => {
    const result = validator(new FormControl('abc'));
    expect(result).toEqual({
      decimal: { valid: false, message: 'Value with no decimal places' }
    });
  });

  it('should return null for empty or null values', () => {
    expect(validator(new FormControl(''))).toBeNull();
    expect(validator(new FormControl(null))).toBeNull();
  });
});
