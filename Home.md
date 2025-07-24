it('should emit stepCriteriaChanged through stepAction$', (done) => {
  service.stepAction$.subscribe((value) => {
    expect(value).toBe('step-1');
    done();
  });
  service.stepCriteriaChanged('step-1');
});
