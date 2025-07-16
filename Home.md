describe('CountryDelegationEmailService', () => {
  let service: CountryDelegationEmailService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [CountryDelegationEmailService]
    });

    service = TestBed.inject(CountryDelegationEmailService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });

  it('should call CallToSearch with params', () => {
    const mockResponse = { id: 1 } as any;
    service.CallToSearch(1).subscribe(res => {
      expect(res).toEqual(mockResponse);
    });

    const req = httpMock.expectOne(req =>
      req.url.includes(`${environment.omegaConsoleAPIUrl}CountryDelegations/1/CountryDelegationsEmail/1`)
    );

    expect(req.request.method).toBe('GET');
    req.flush(mockResponse);
  });

  it('should create email template', () => {
    const body = { templateId: 1 } as any;
    service.createEmailTemplate(body).subscribe(res => {
      expect(res).toEqual(body);
    });

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}emailTemplate`);
    expect(req.request.method).toBe('POST');
    req.flush(body);
  });

  it('should update email template', () => {
    const body = { Id: 123, templateId: 1 } as any;
    service.updateEmailTemplate(body).subscribe(res => {
      expect(res).toEqual(body);
    });

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}emailTemplate/123`);
    expect(req.request.method).toBe('PUT');
    req.flush(body);
  });

  it('should delete a template', () => {
    service.deleteTemplate('123').subscribe(res => {
      expect(res).toBeUndefined();
    });

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}emailTemplate/123`);
    expect(req.request.method).toBe('DELETE');
    req.flush(null);
  });

  it('should create country delegation', () => {
    const body = { name: 'Test' } as any;
    service.createCountryDelegation('CD1', body).subscribe(res => {
      expect(res).toEqual(body);
    });

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}countryDelegations/CD1/CountryDelegationsEmail`);
    expect(req.request.method).toBe('POST');
    req.flush(body);
  });

  it('should update country delegation', () => {
    const body = { id: 2, name: 'Updated' } as any;
    service.updateCountryDelegation(body).subscribe(res => {
      expect(res).toEqual(body);
    });

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}countryDelegations/2/CountryDelegationsEmail/2`);
    expect(req.request.method).toBe('PUT');
    req.flush(body);
  });

  it('should get templates', () => {
    const mockTemplates = [{ id: 1, name: 'Template1' }];
    service.getTemplates(10).subscribe(res => {
      expect(res).toEqual(mockTemplates);
    });

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Emails/10/Template`);
    expect(req.request.method).toBe('GET');
    req.flush(mockTemplates);
  });

  it('should get email types', () => {
    const mockEmailTypes = [{ code: 'CONFIRM', description: 'Confirm' }];
    service.getEmailTypes().subscribe(res => {
      expect(res).toEqual(mockEmailTypes);
    });

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}EmailTypes`);
    expect(req.request.method).toBe('GET');
    req.flush(mockEmailTypes);
  });

  it('should get field variables', () => {
    const mockVars = ['VAR1', 'VAR2'];
    service.getFieldVariables().subscribe(res => {
      expect(res).toEqual(mockVars);
    });

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}EmailTemplate/GetEmailTemplateVarables`);
    expect(req.request.method).toBe('GET');
    req.flush(mockVars);
  });

  it('should get template variables', () => {
    const mockVars = ['X', 'Y'];
    service.getTemplateVariables(5, 7).subscribe(res => {
      expect(res).toEqual(mockVars);
    });

    const req = httpMock.expectOne(`${environment.omegaConsoleAPIUrl}Emails/5/Template/7`);
    expect(req.request.method).toBe('GET');
    req.flush(mockVars);
  });

  it('should reset allDataModel fields', () => {
    const model: any = {};
    service.resetAllDataModel(model);
    expect(model.searchCountryDelegationEmail).toBeTruthy();
    expect(model.countryDelegationEmailModel).toBeTruthy();
  });

  it('should return new EmailTemplate', () => {
    const result = service.emptyTemplate();
    expect(result).toBeTruthy();
  });

  it('should return new TemplateVariable', () => {
    const result = service.emptyTemplateVariable();
    expect(result).toBeTruthy();
  });
});


});