describe('decimalValidator (integer = false)', () => {
  const validator = decimalValidator(false);

  it('should return null for valid decimal values (0-2 decimals)', () => {
    expect(validator(new FormControl('123'))).toBeNull();
    expect(validator(new FormControl('123.4'))).toBeNull();
    expect(validator(new FormControl('123.45'))).toBeNull();
    expect(validator(new FormControl('0.99'))).toBeNull();
  });

  it('should return error for more than 2 decimal places', () => {
    const result = validator(new FormControl('123.456'));
    expect(result).toEqual({
      decimal: { valid: false, message: 'Value can have up to 2 decimal places' }
    });
  });

  it('should return error for non-numeric values', () => {
    const result = validator(new FormControl('abc'));
    expect(result).toEqual({
      decimal: { valid: false, message: 'Value can have up to 2 decimal places' }
    });
  });

  it('should return null for empty or null values', () => {
    expect(validator(new FormControl(''))).toBeNull();
    expect(validator(new FormControl(null))).toBeNull();
  });
});