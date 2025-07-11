import { ArrayOrderByPipe } from './orderby.pipe';

describe('ArrayOrderByPipe', () => {
  let pipe: ArrayOrderByPipe;

  beforeEach(() => {
    pipe = new ArrayOrderByPipe();
  });

  it('should sort array of objects by specified field (ascending)', () => {
    const input = [
      { name: 'Charlie' },
      { name: 'Alice' },
      { name: 'Bob' }
    ];
    const result = pipe.transform(input, 'name');
    expect(result).toEqual([
      { name: 'Alice' },
      { name: 'Bob' },
      { name: 'Charlie' }
    ]);
  });

  it('should return empty array if input is not an array', () => {
    const result = pipe.transform(null, 'name');
    expect(result).toEqual([]);
  });

  it('should return original array if all field values are equal', () => {
    const input = [
      { age: 30 },
      { age: 30 },
      { age: 30 }
    ];
    const result = pipe.transform(input, 'age');
    expect(result).toEqual(input);
  });

  it('should handle numeric sorting', () => {
    const input = [
      { age: 40 },
      { age: 20 },
      { age: 30 }
    ];
    const result = pipe.transform(input, 'age');
    expect(result).toEqual([
      { age: 20 },
      { age: 30 },
      { age: 40 }
    ]);
  });

  it('should not fail if field does not exist', () => {
    const input = [
      { age: 40 },
      { age: 20 }
    ];
    const result = pipe.transform(input, 'name');
    expect(result).toEqual(input); // remains unchanged
  });
});
