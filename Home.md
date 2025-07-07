it('should unsubscribe from subscriptions on ngOnDestroy', () => {
  // Creamos 3 objetos con spy a `unsubscribe`
  const sub1 = jasmine.createSpyObj('Subscription', ['unsubscribe']);
  const sub2 = jasmine.createSpyObj('Subscription', ['unsubscribe']);
  const sub3 = jasmine.createSpyObj('Subscription', ['unsubscribe']);

  // Asignamos los mocks directamente al componente
  component['sub1'] = sub1;
  component['sub2'] = sub2;
  component['formSubscription'] = sub3;

  // Ejecutamos
  component.ngOnDestroy();

  // Verificamos que se haya llamado a unsubscribe en todos
  expect(sub1.unsubscribe).toHaveBeenCalled();
  expect(sub2.unsubscribe).toHaveBeenCalled();
  expect(sub3.unsubscribe).toHaveBeenCalled();
});
