it('should return error when getResourceDetail fails', () => {
  service.getResourceDetail('123').subscribe({
    next: () => fail('should have failed'),
    error: (err) => {
      expect(err).toBeTruthy();
    }
  });

  const req = httpTestingController.expectOne(`${environment.uriLanding}Resources/123`);
  req.flush('Error', { status: 500, statusText: 'Internal Server Error' });
});


it('should return error when saveResource fails', () => {
  const resource: Resource = new Resource('abc', []);

  service.saveResource(resource).subscribe({
    next: () => fail('should have failed'),
    error: (err) => {
      expect(err).toBeTruthy();
    }
  });

  const req = httpTestingController.expectOne(`${environment.uriLanding}Resources`);
  expect(req.request.method).toBe('POST');
  req.flush('Error', { status: 500, statusText: 'Internal Server Error' });
});

it('should return error when updateResource fails', () => {
  const resource: Resource = new Resource('abc', []);

  service.updateResource(resource).subscribe({
    next: () => fail('should have failed'),
    error: (err) => {
      expect(err).toBeTruthy();
    }
  });

  const req = httpTestingController.expectOne(`${environment.uriLanding}Resources/abc`);
  expect(req.request.method).toBe('PUT');
  req.flush('Error', { status: 500, statusText: 'Internal Server Error' });
});

it('should return error when deleteResource fails', () => {
  service.deleteResource('abc123').subscribe({
    next: () => fail('should have failed'),
    error: (err) => {
      expect(err).toBeTruthy();
    }
  });

  const req = httpTestingController.expectOne(`${environment.uriLanding}Resources/abc123`);
  expect(req.request.method).toBe('DELETE');
  req.flush('Error', { status: 500, statusText: 'Internal Server Error' });
});
