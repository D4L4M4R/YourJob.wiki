it('should return true in checkDuplicateLeaseLoanPricing when pricingType is Loan and duplicate pricingId exists', () => {
  component.pricingType = PricingType.loan;
  component.form = new FormGroup({
    loan: new FormArray([
      new FormGroup({
        pricingId: new FormControl('duplicate-id')
      }),
      new FormGroup({
        pricingId: new FormControl('another-id')
      })
    ])
  });

  // Simula que el pricing que está editando tiene un id que ya está en la lista
  component.form.setControl('loan', new FormArray([
    new FormGroup({ pricingId: new FormControl('duplicate-id') }),
    new FormGroup({ pricingId: new FormControl('another-id') })
  ]));

  component.currentIndex = 1; // distinto del índice donde está el duplicado

  const duplicate = component['checkDuplicateLeaseLoanPricing']('duplicate-id');
  expect(duplicate).toBeTrue();
});


it('should return false in checkDuplicateLeaseLoanPricing when pricingType is not Lease or Loan', () => {
  component.pricingType = PricingType.sale;
  component.form = new FormGroup({
    sale: new FormArray([])
  });

  const result = component['checkDuplicateLeaseLoanPricing']('any-id');
  expect(result).toBeFalse();
});
