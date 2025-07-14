it('should return error from deletePartner on failure', () => {
  service.deletePartner('123').subscribe({
    next: () => fail('Expected error'),
    error: (error) => {
      expect(error).toBeTruthy();
    }
  });

  // wait 4 retries
  for (let i = 0; i < 4; i++) {
    const req = httpTestingController.expectOne(`${baseUrl}/123`);
    expect(req.request.method).toBe('DELETE');
    req.flush('error', { status: 500, statusText: 'Server Error' });
  }
});
