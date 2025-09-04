describe('LogErrorsComponent actions: paginate & delete flows', () => {
  let component: LogErrorsComponent;
  let fixture: ComponentFixture<LogErrorsComponent>;
  let dialog: MatDialog;
  let svc: LogErrorsService;

  beforeEach(() => {
    fixture = TestBed.createComponent(LogErrorsComponent);
    component = fixture.componentInstance;
    dialog = TestBed.inject(MatDialog);
    svc = TestBed.inject(LogErrorsService);

    fixture.detectChanges();

    // Make form valid for paginate/search scenarios
    component.logErrorsSearchForm.patchValue({
      id: '',
      logErrorStatus: 'Open',
      environment: '',
      pageSize: '10',
      pageIndex: '1',
      totalCount: ''
    });
  });

  it('onPaginateChange should call onPerformSearch with (pageIndex+1, pageSize)', () => {
    const spySearch = spyOn(component, 'onPerformSearch').and.callThrough();

    const ev = { pageIndex: 0, pageSize: 25 } as any; // PageEvent-like
    component.onPaginateChange(ev);

    expect(spySearch).toHaveBeenCalledWith(1, 25);
  });

  it('onDelete should open confirm dialog with expected text', () => {
    const spyOpenConfirm = spyOn(component, 'openConfirmDialogToDelete').and.callThrough();
    component.onDelete();
    expect(spyOpenConfirm).toHaveBeenCalledWith('Are you sure to delete?');
  });

  it('openConfirmDialogToDelete: success path (all 204) -> shows success and clears selection + triggers search', () => {
    // Arrange dialog closes with "true"
    spyOn(dialog, 'open').and.returnValue({ afterClosed: () => of(true) } as any);
    // Mock deleteLog: all 204
    (svc as any).deleteLog = jasmine.createSpy('deleteLog').and.callFake((id: string) =>
      of(new HttpResponse<any>({ status: 204 }))
    );

    // Prepare selection with two ids
    const rows = [{ id: 'log1' } as any, { id: 'log2' } as any];
    rows.forEach(r => component.selection.select(r));

    const spyOpenDialog = spyOn<any>(component, 'openDialog').and.stub();
    const spySearch = spyOn(component, 'onPerformSearch').and.stub();

    // Act
    component.openConfirmDialogToDelete('Sure?');

    // Assert
    expect((svc as any).deleteLog).toHaveBeenCalledTimes(2);
    expect(spyOpenDialog).toHaveBeenCalledWith('All delete operations have been completed successfully');
    expect(component.selection.selected.length).toBe(0);
    expect(spySearch).toHaveBeenCalled();
  });

  it('openConfirmDialogToDelete: partial failures (one non-204) -> shows failures count', () => {
    spyOn(dialog, 'open').and.returnValue({ afterClosed: () => of(true) } as any);

    // First 204, second 500
    (svc as any).deleteLog = jasmine.createSpy('deleteLog').and.returnValues(
      of(new HttpResponse<any>({ status: 204 })),
      of(new HttpResponse<any>({ status: 500 }))
    );

    component.selection.select({ id: 'a' } as any);
    component.selection.select({ id: 'b' } as any);

    const spyOpenDialog = spyOn<any>(component, 'openDialog').and.stub();

    component.openConfirmDialogToDelete('Sure?');

    expect((svc as any).deleteLog).toHaveBeenCalledTimes(2);
    expect(spyOpenDialog).toHaveBeenCalledWith('1 delete operations have failed');
  });

  it('openConfirmDialogToDelete: API error -> shows error message', () => {
    spyOn(dialog, 'open').and.returnValue({ afterClosed: () => of(true) } as any);

    (svc as any).deleteLog = jasmine.createSpy('deleteLog').and.returnValue(
      // Simulate service error with .message (component uses err.message ?? 'Some error')
      // Could also include friendlyMessage if you adapt the component accordingly.
      // eslint-disable-next-line rxjs/no-ignored-error
      throwError(() => ({ message: 'Oops' }))
    );

    component.selection.select({ id: 'x' } as any);

    const spyOpenDialog = spyOn<any>(component, 'openDialog').and.stub();

    component.openConfirmDialogToDelete('Sure?');

    expect((svc as any).deleteLog).toHaveBeenCalledTimes(1);
    expect(spyOpenDialog).toHaveBeenCalledWith('Oops');
  });
});
