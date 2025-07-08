it('should clear interval and unsubscribe on destroy', () => {
  const intervalId = setInterval(() => {}, 1000);
  component.interval = intervalId;

  const subMock = jasmine.createSpyObj('Subscription', ['unsubscribe']);
  component.sub = subMock;

  spyOn(window, 'clearInterval');

  component.ngOnDestroy();

  expect(clearInterval).toHaveBeenCalledWith(intervalId);
  expect(subMock.unsubscribe).toHaveBeenCalled();
});


it('should set interval to call checkErrors if user is admin', fakeAsync(() => {
  const authService = TestBed.inject(AuthService);
  spyOn(authService, 'isAdmin').and.returnValue(true);
  const service = TestBed.inject(HomeLogsService);

  spyOn(service, 'checkErrors');

  fixture = TestBed.createComponent(ErrorsCounterComponent);
  component = fixture.componentInstance;
  fixture.detectChanges();

  component.ngAfterViewInit();
  tick(60000);

  expect(service.checkErrors).toHaveBeenCalled();
  discardPeriodicTasks();
}));

it('should handle error in subscription of ngOnInit', () => {
  const consoleSpy = spyOn(console, 'log');
  const mockError = { friendlyMessage: 'Custom error' };
  const service = TestBed.inject(HomeLogsService);
  (service as any).errorsCounter$ = new Observable((observer) => {
    observer.error(mockError);
  });

  fixture = TestBed.createComponent(ErrorsCounterComponent);
  component = fixture.componentInstance;
  fixture.detectChanges();

  component.ngOnInit();

  expect(consoleSpy).toHaveBeenCalledWith('Custom error');
});
