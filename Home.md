describe('Summary class', () => {
  it('should create an instance with title and errors', () => {
    const title = 'Validation Errors';
    const errors = {
      'Field A': ['Error A1', 'Error A2'],
      'Field B': ['Error B1']
    };

    const summary = new (component.data.constructor as any)(title, errors);

    expect(summary.title).toBe(title);
    expect(summary.errors).toEqual(errors);
  });
});
