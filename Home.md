it('should emit onActionInText event when removeText is called', () => {
  // Asegúrate de que la instancia esté inicializada
  fixture = TestBed.createComponent(SpecialOfferTextComponent);
  component = fixture.componentInstance;
  fixture.detectChanges();

  spyOn(component.onActionInText, 'emit');

  component.removeText(1, 2);

  expect(component.onActionInText.emit).toHaveBeenCalledWith({ offerIndex: 1, textIndex: 2 });
});
