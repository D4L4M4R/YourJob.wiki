import { EntityTypeNamePipe } from './entity-type-name.pipe';
import { EnumServiceBusEntityType } from '../enums/enumEntityType';

describe('EntityTypeNamePipe', () => {
  let pipe: EntityTypeNamePipe;

  beforeEach(() => {
    pipe = new EntityTypeNamePipe();
  });

  it('should return the enum name for a valid numeric value', () => {
    const input = 1;
    const expected = EnumServiceBusEntityType[1];
    expect(pipe.transform(input)).toBe(expected);
  });

  it('should return the value if input is undefined', () => {
    expect(pipe.transform(undefined)).toBeUndefined();
  });

  it('should return the value if input is not a number', () => {
    const input = 'NotANumber';
    expect(pipe.transform(input)).toBe(input);
  });

  it('should return the input if value is a number but not in enum', () => {
    const input = 9999;
    expect(pipe.transform(input)).toBeUndefined();
  });

  it('should handle exceptions gracefully and return input', () => {
    spyOnProperty(EnumServiceBusEntityType, '999').and.throwError('Access error');
    expect(pipe.transform(999)).toBe(999);
  });
});
