it('should redirect and return false if code is null (undefined case)', () => {
  spyOn(window, 'alert');
  const route = createSnapshot(null, 'edit'); // null simula "undefined" en Angular paramMap

  const result = guard.canActivate(route, dummyState);

  expect(window.alert).toHaveBeenCalledWith('Invalid owner code null');
  expect(mockRouter.navigate).toHaveBeenCalledWith(['/owners']);
  expect(result).toBeFalse();
});
