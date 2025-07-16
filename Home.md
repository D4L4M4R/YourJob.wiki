it('should show dialog with error message on onLoadError', () => {
  const dialogSpy = spyOn(component as any, 'openDialog');
  const error = { friendlyMessage: 'Error al cargar' } as any;

  component.onLoadError(error);

  expect(dialogSpy).toHaveBeenCalledWith('Error al cargar');
});

it('should assign country ID in onAssignCountry', () => {
  component.onAssignCountry('DE');
  expect(component.countryId).toBe('DE');
});

it('should delete template and reload if template exists in model', () => {
  spyOn(window, 'confirm').and.returnValue(true);
  const dialogSpy = spyOn(component as any, 'openDialog');
  const loadInfoSpy = spyOn(component as any, 'loadInfo');

  component.model = {
    emailTemplateConfig: {
      results: [{ Id: 123 }]
    }
  } as any;

  mockService.deleteTemplate.and.returnValue(of({}));

  component.onTemplateDelete(123);

  expect(mockService.deleteTemplate).toHaveBeenCalledWith('123');
  expect(dialogSpy).toHaveBeenCalledWith('Template 123 deleted correctly');
  expect(loadInfoSpy).toHaveBeenCalled();
});

it('should update page and size on paginate change and call loadInfo', () => {
  const loadInfoSpy = spyOn(component as any, 'loadInfo');

  component.onPaginateChange({ pageIndex: 2, pageSize: 20 } as any);

  expect(component.page).toBe(2);
  expect(component.pageSize).toBe(20);
  expect(loadInfoSpy).toHaveBeenCalled();
});

it('should call loadInfo in onPerformSearch', () => {
  const loadInfoSpy = spyOn(component as any, 'loadInfo');
  component.onPerformSearch();
  expect(loadInfoSpy).toHaveBeenCalled();
});
