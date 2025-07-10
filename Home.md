it('should add a location to the offer chip', () => {
  const mockEvent = {
    chipInput: { inputElement: document.createElement('input') },
    value: 'Sevilla'
  };

  component.chips.offerChips = [{ locations: [], fuels: [], models: [] }];
  (component as any).addLocation(mockEvent, 0);

  expect(component.chips.offerChips[0].locations).toContain('Sevilla');
});
