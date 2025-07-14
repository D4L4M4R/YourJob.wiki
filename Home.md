it('should return combo partners from getPartnersCombo', () => {
  service.getPartnersCombo().subscribe(data => {
    const marketplaces = data as Marketplace[];
    expect(marketplaces.length).toBe(1);
    expect(marketplaces[0].text).toBe('Partner 1');
    expect((marketplaces[0].value as string)).toBe('CODE1');
  });

  const req = httpTestingController.expectOne(baseUrl);
  expect(req.request.method).toBe('GET');
  req.flush([mockPartner]);
});

it('should delete partner with deletePartner', () => {
  service.deletePartner('123').subscribe(data => {
    expect(data).toBeNull(); // antes: toBeUndefined()
  });

  const req = httpTestingController.expectOne(`${baseUrl}/123`);
  expect(req.request.method).toBe('DELETE');
  req.flush(null); // null → .toBeNull()
});

it('should return error from deletePartner on failure', () => {
  service.deletePartner('123').subscribe({
    next: () => fail('Expected error'),
    error: (error) => expect(error).toBeTruthy()
  });

  const req = httpTestingController.expectOne(`${baseUrl}/123`);
  expect(req.request.method).toBe('DELETE');
  req.flush('error', { status: 500, statusText: 'Server Error' }); // Faltaba esta línea
});
