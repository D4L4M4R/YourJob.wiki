  it('should return new Resource when getResourceDetail is called with id 0', () => {
    service.getResourceDetail('0').subscribe(data => {
      expect(data).toEqual(new Resource('', []));
    });
    // No HTTP request expected in este caso porque devuelve directamente un `of()`
  });

  it('should return resource detail when getResourceDetail is called with valid id', () => {
    const mockResource: Resource = { id: 'abc123', i18nitems: [] };

    service.getResourceDetail('abc123').subscribe(data => {
      expect(data).toEqual(mockResource);
    });

    const req = httpTestingController.expectOne(`${environment.uriLanding}Resources/abc123`);
    expect(req.request.method).toBe('GET');
    req.flush(mockResource);
  });

  it('should save resource when saveResource is called', () => {
    const resource: Resource = { id: '', i18nitems: [] };

    service.saveResource(resource).subscribe(data => {
      expect(data).toEqual(resource);
    });

    const req = httpTestingController.expectOne(`${environment.uriLanding}Resources`);
    expect(req.request.method).toBe('POST');
    expect(req.request.body).toEqual(resource);
    req.flush(resource);
  });

  it('should update resource when updateResource is called', () => {
    const resource: Resource = { id: 'abc123', i18nitems: [] };

    service.updateResource(resource).subscribe(data => {
      expect(data).toEqual(resource);
    });

    const req = httpTestingController.expectOne(`${environment.uriLanding}Resources/abc123`);
    expect(req.request.method).toBe('PUT');
    expect(req.request.body).toEqual(resource);
    req.flush(resource);
  });

  it('should delete resource when deleteResource is called', () => {
    service.deleteResource('abc123').subscribe(data => {
      expect(data).toBeUndefined(); // porque devuelve void
    });

    const req = httpTestingController.expectOne(`${environment.uriLanding}Resources/abc123`);
    expect(req.request.method).toBe('DELETE');
    req.flush(null);
  });
