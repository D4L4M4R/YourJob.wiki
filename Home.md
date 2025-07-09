it('should emit onActionInText event when removeText is called', () => {
  spyOn(component.onActionInText, 'emit');

  // Llama al método sobre la instancia real
  component.removeText(1, 2);

  expect(component.onActionInText.emit).toHaveBeenCalledWith({ offerIndex: 1, textIndex: 2 });
});
