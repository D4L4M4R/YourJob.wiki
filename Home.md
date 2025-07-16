  it('should set initial values in ngOnInit', () => {
    component.route = {
      parent: { data: of({}) },
      snapshot: {
        paramMap: {
          get: (key: string) => {
            if (key === 'id') return '123';
            if (key === 'code') return 'ES';
          }
        }
      },
      queryParams: of({ cdName: 'Test' })
    } as any;

    spyOn(component as any, 'loadInfo');
    spyOn(component.service, 'getEmailTypes').and.returnValue(of([]));

    component.ngOnInit();

    expect(component.countryDelegationId).toBe('123');
    expect(component.ownerCode).toBe('ES');
    expect(component.countryDelegationName).toBe('Test');
    expect(component.orderBy).toBe('Id');
  });

  it('should navigate onTemplateEdit', () => {
    const routerSpy = spyOn(component['router'], 'navigate');
    component.ownerCode = 'ES';
    component.countryDelegationId = '123';

    component.onTemplateEdit(5);

    expect(routerSpy).toHaveBeenCalledWith(['owners', 'ES', 'countryDelegationEmailWizard', '123', 5]);
  });

  it('should delete template and reload onTemplateDelete', () => {
    const service = component['service'];
    const dialogSpy = spyOn(component as any, 'openDialog');
    spyOn(window, 'confirm').and.returnValue(true);

    component.ownerCode = 'ES';
    component.countryDelegationId = '123';
    component.model = {
      emailTemplateConfig: {
        results: [{ Id: 5 }]
      }
    } as any;

    spyOn(component as any, 'loadInfo');
    service.deleteTemplate = jasmine.createSpy().and.returnValue(of({}));

    component.onTemplateDelete(5);

    expect(service.deleteTemplate).toHaveBeenCalledWith('5');
    expect(dialogSpy).toHaveBeenCalledWith('Template 5 deleted correctly');
    expect(component['loadInfo']).toHaveBeenCalled();
  });

  it('should handle onSaveComplete correctly', () => {
    const dialogSpy = spyOn(component as any, 'openDialog');
    const data = { id: 1 } as CountryDelegationEmail;

    component.onSaveComplete(data);

    expect(component.model).toEqual(data);
    expect(dialogSpy).toHaveBeenCalledWith('Country delegation email saved correctly');
  });

  it('should update countryId and call loadInfo in onNewCriteria', () => {
    spyOn(component as any, 'loadInfo');
    component.onNewCriteria({ countryId: 'FR' });

    expect(component.countryId).toBe('FR');
    expect(component['loadInfo']).toHaveBeenCalled();
  });

  it('should unsubscribe from all in ngOnDestroy', () => {
    component.sub = { unsubscribe: jasmine.createSpy() } as any;
    component.sub2 = { unsubscribe: jasmine.createSpy() } as any;
    component.sub3 = { unsubscribe: jasmine.createSpy() } as any;
    component.sub4 = { unsubscribe: jasmine.createSpy() } as any;
    component.sub5 = { unsubscribe: jasmine.createSpy() } as any;
    component.sub6 = { unsubscribe: jasmine.createSpy() } as any;
    component.deleteSub = { unsubscribe: jasmine.createSpy() } as any;
    component.subCountries = { unsubscribe: jasmine.createSpy() } as any;
    component.templatesSub = { unsubscribe: jasmine.createSpy() } as any;
    component.emailTypesSub = { unsubscribe: jasmine.createSpy() } as any;

    component.ngOnDestroy();

    expect(component.sub!.unsubscribe).toHaveBeenCalled();
    expect(component.sub2!.unsubscribe).toHaveBeenCalled();
    expect(component.sub3!.unsubscribe).toHaveBeenCalled();
    expect(component.sub4!.unsubscribe).toHaveBeenCalled();
    expect(component.sub5!.unsubscribe).toHaveBeenCalled();
    expect(component.sub6!.unsubscribe).toHaveBeenCalled();
    expect(component.deleteSub!.unsubscribe).toHaveBeenCalled();
    expect(component.subCountries!.unsubscribe).toHaveBeenCalled();
    expect(component.templatesSub!.unsubscribe).toHaveBeenCalled();
    expect(component.emailTypesSub!.unsubscribe).toHaveBeenCalled();
  });

  it('should call onOwnerChange and onCountryChanged in getCountries', () => {
    const ownersServiceMock = {
      countries$: of([{ code: 'ES', name: 'Spain' }]),
      onOwnerChange: jasmine.createSpy(),
      onCountryChanged: jasmine.createSpy()
    };
    component['ownersService'] = ownersServiceMock;
    component.ownerCode = 'ES';

    component.getCountries();

    expect(component.countryId).toBe('ES');
    expect(ownersServiceMock.onCountryChanged).toHaveBeenCalled();
    expect(ownersServiceMock.onOwnerChange).toHaveBeenCalledWith('ES');
  });
