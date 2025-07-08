import { FormControl } from '@angular/forms';
import { commaValidator } from './custom-validators'; // Ajusta el path si es necesario

describe('commaValidator', () => {
  const validator = commaValidator();

  it('should return null for null value', () => {
    expect(validator(new FormControl(null))).toBeNull();
  });

  it('should return null for empty string', () => {
    expect(validator(new FormControl(''))).toBeNull();
  });

  it('should return null for string without comma', () => {
    expect(validator(new FormControl('123.45'))).toBeNull();
    expect(validator(new FormControl('abc.def'))).toBeNull();
  });

  it('should return error for string with comma', () => {
    expect(validator(new FormControl('123,45'))).toEqual({
      comma: { valid: false, message: "Value can not include ','" }
    });
    expect(validator(new FormControl('abc,def'))).toEqual({
      comma: { valid: false, message: "Value can not include ','" }
    });
  });
});


