it('should clear interval and unsubscribe on destroy', () => {
  fixture = TestBed.createComponent(ErrorsCounterComponent);
  component = fixture.componentInstance;

  const intervalId = setInterval(() => {}, 1000);
  component.interval = intervalId;

  const subMock = jasmine.createSpyObj('Subscription', ['unsubscribe']);
  component.sub = subMock;

  spyOn(window, 'clearInterval');

  component.ngOnDestroy();

  expect(clearInterval).toHaveBeenCalledWith(intervalId);
  expect(subMock.unsubscribe).toHaveBeenCalled();
});
