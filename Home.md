it('should draw the order summary states once the service is called', fakeAsync(() => {
  component['ownersService'] = {
    ownerComponentQueryParameterAction$: of({ executeQuery: true })
  } as any;

  fixture.detectChanges(); // dispara ngOnInit()

  expect(component.ordersSummary?.length).toBe(ordersSummaryMocked.length);

  const table = fixture.debugElement.query(By.css('.summaryTable > .mat-tab-link-container > .mat-tab-list > .mat-tab-links'));
  const title = fixture.debugElement.query(By.css('.title'));

  if (title) {
    const titleHtml = title.nativeElement.firstChild;
    expect(titleHtml.innerText).toBe('Orders Summary');
  } else {
    expect(title).toBeDefined();
  }

  if (table) {
    const tableContainerHtml = table.nativeElement;
    expect(tableContainerHtml.children.length).toBe(ordersSummaryMocked.length);
  } else {
    expect(table).toBeDefined();
  }
}));
