it('should add a fuel to the offer chip', () => {
  const mockEvent = {
    chipInput: { inputElement: document.createElement('input') },
    value: 'gasolina'
  };

  // Asegura que haya una entrada en offerChips para el índice 0
  component.chips.offerChips = [{ fuels: [], locations: [], models: [] }];

  // Llamada directa al método privado
  (component as any).addFuel(mockEvent, 0);

  expect(component.chips.offerChips[0].fuels).toContain('gasolina');
});
