it('should catch error in createEmailTemplate', () => {
  const template = new EmailTemplate();

  service.createEmailTemplate(template).subscribe({
    next: () => fail('Expected error, but got success'),
    error: (err) => {
      expect(err).toBeTruthy();
    }
  });

  const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}emailTemplate`);
  expect(req.request.method).toBe('POST');
  req.flush('Error', { status: 500, statusText: 'Server Error' });
});


it('should catch error in getTemplates', () => {
  service.getTemplates(1).subscribe({
    next: () => fail('Expected error'),
    error: (err) => {
      expect(err).toBeTruthy();
    }
  });

  const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Emails/1/Template`);
  expect(req.request.method).toBe('GET');
  req.flush('Error', { status: 500, statusText: 'Internal Server Error' });
});

it('should catch error in getEmailTypes', () => {
  service.getEmailTypes().subscribe({
    next: () => fail('Expected error'),
    error: (err) => {
      expect(err).toBeTruthy();
    }
  });

  const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}EmailTypes`);
  expect(req.request.method).toBe('GET');
  req.flush('Error', { status: 500, statusText: 'Internal Server Error' });
});

it('should catch error in getFieldVariables', () => {
  service.getFieldVariables().subscribe({
    next: () => fail('Expected error'),
    error: (err) => {
      expect(err).toBeTruthy();
    }
  });

  const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}EmailTemplate/GetEmailTemplateVarables`);
  expect(req.request.method).toBe('GET');
  req.flush('Error', { status: 404, statusText: 'Not Found' });
});

it('should catch error in deleteTemplate', () => {
  service.deleteTemplate('123').subscribe({
    next: () => fail('Expected error'),
    error: (err) => {
      expect(err).toBeTruthy();
    }
  });

  const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}emailTemplate/123`);
  expect(req.request.method).toBe('DELETE');
  req.flush('Error', { status: 403, statusText: 'Forbidden' });
});
