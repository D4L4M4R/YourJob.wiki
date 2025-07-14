it('should return error from deletePartner on failure', () => {
  service.deletePartner('123').subscribe({
    next: () => fail('Expected error'),
    error: (error) => {
      expect(error).toBeTruthy();
    }
  });

  const req = httpTestingController.expectOne(`${baseUrl}/123`);
  expect(req.request.method).toBe('DELETE');

  // ⬅️ Esta línea es la que te faltaba:
  req.flush('error', { status: 500, statusText: 'Server Error' });
});
