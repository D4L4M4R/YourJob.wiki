it('should emit criteriaChanged through orderSearcherTypeAction$', (done) => {
  const criteria = new OrdersCriteria('ES', 'ES');
  service.orderSearcherTypeAction$.subscribe((value) => {
    expect(value).toBe(criteria);
    done();
  });
  service.criteriaChanged(criteria);
});
