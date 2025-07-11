it('should navigate on error in resolver', () => {
  mockActivatedRoute.data = of({
    resourceDataResolver: {
      error: 'Error message'
    } as ResourceResolved
  });

  fixture = TestBed.createComponent(ResourceDetailComponent);
  component = fixture.componentInstance;
  fixture.detectChanges();

  expect(mockRouter.navigate).toHaveBeenCalledWith(['resources'], {
    queryParamsHandling: 'preserve'
  });
});
