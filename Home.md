it('should reset stockReport if ownerId is empty or ALL', () => {
  component.stockReport = [{ Id: 'test' }] as any;
  component.onNewCriteria({ ownerId: 'ALL' });
  expect(component.stockReport.length).toBe(0);
});

it('should call onPerformSearch if ownerId is valid', () => {
  const spy = spyOn(component, 'onPerformSearch');
  component.onNewCriteria({ ownerId: 'ES' });
  expect(spy).toHaveBeenCalledWith(component.pageIndex, component.pageSize);
});


it('should call onPerformSearch with updated pagination', () => {
  const spy = spyOn(component, 'onPerformSearch');
  const event = { pageIndex: 2, pageSize: 50 } as PageEvent;

  component.onPaginateChange(event);

  expect(spy).toHaveBeenCalledWith(3, 50); // porque suma 1 al pageIndex
});

it('should call criteriaChanged with correct criteria', () => {
  const spy = spyOn(mockService, 'criteriaChanged');
  component.ownerId = 'ES';
  component.onPerformSearch(1, 10);

  expect(spy).toHaveBeenCalledWith(jasmine.objectContaining({
    ownerId: 'ES',
    page: 1,
    pageSize: 10
  }));
});

it('should show alert if stockReport is empty', () => {
  component.stockReport = [];
  const alertSpy = spyOn(window, 'alert');
  component.onDownloadReport();
  expect(alertSpy).toHaveBeenCalledWith('Select an owner to export the data');
});

it('should call reportRequested if stockReport has data', () => {
  component.ownerId = 'ES';
  component.stockReport = [{ Id: '1' }] as any;
  const spy = spyOn(mockService, 'reportRequested');
  component.onDownloadReport();
  expect(spy).toHaveBeenCalledWith('ES');
});
