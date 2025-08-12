cmService = jasmine.createSpyObj<CampaignModificationService>(
  'CampaignModificationService',
  ['updateCampaignAllInfo', 'updateCampaignDetail']
);

mapperSvc = jasmine.createSpyObj<CampaignModificationMapperService>(
  'CampaignModificationMapperService',
  ['mapDataToCampaignEdit', 'mapDataToCampaignCreation', 'mapCampaignModificationEntityToCampaignDetail']
);



it('should process Published draft: all OK -> onSaveComplete + resetFormStatuses + resume dialog', () => {
  const route = routeWithResolved({
    error: null,
    campaignDetail: { draft: true, campaignStatus: CarStatusTypes[CarStatusTypes.Published] },
    campaignModificationEntity: { images: [{}], leasingPrices: [], salePrices: [], loanPrices: [] }
  }, 1);

  const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);

  // marcar cambios en Metadata para que callAPI actúe
  (comp as any)._formStatuses = new Map<TabType, boolean>([[TabType.Metadata, true]]);

  mapperSvc.mapDataToCampaignEdit.and.returnValue({ any: 'edit' });

  const OK = EnumStatusApiCall.OK;
  cmService.updateCampaignAllInfo.and.returnValue(of({
    campaign: { status: OK, message: 'ok' },
    images:  { status: OK, message: 'ok' },
    lease:   { status: OK, message: 'ok' },
    sale:    { status: OK, message: 'ok' },
    loan:    { status: OK, message: 'ok' },
  }));

  const spySave = spyOn<any>(comp, 'onSaveComplete').and.callThrough();
  const spyOpenResume = spyOn<any>(comp, 'openResumeCallApiDialog').and.callThrough();

  comp.ngOnInit();
  comp.setSubmitResult(true);
  formStatusSvc.sendAPI$.next();

  expect(spySave).toHaveBeenCalled();
  expect(spyOpenResume).toHaveBeenCalled();
  expect(formStatusSvc.resetFormStatuses).toHaveBeenCalled();
  expect(mapperSvc.mapCampaignModificationEntityToCampaignDetail).toHaveBeenCalled();
  expect(dialog.open).toHaveBeenCalledWith(ResumeApiCallsDialogComponent, jasmine.any(Object));
});

it('should process PublishingError: OK string -> onSaveComplete + resume dialog', () => {
  const route = routeWithResolved({
    error: null,
    campaignDetail: { campaignStatus: CarStatusTypes[CarStatusTypes.PublishingError] },
    campaignModificationEntity: {}
  }, 1);

  const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);

  (comp as any)._formStatuses = new Map<TabType, boolean>([[TabType.Metadata, true]]);
  mapperSvc.mapDataToCampaignCreation.and.returnValue({ creation: true });
  cmService.updateCampaignDetail.and.returnValue(of({ status: EnumStatusApiCall[EnumStatusApiCall.OK], message: 'ok' }));

  const spySave = spyOn<any>(comp, 'onSaveComplete').and.callThrough();
  const spyOpenResume = spyOn<any>(comp, 'openResumeCallApiDialog').and.callThrough();

  comp.ngOnInit();
  comp.setSubmitResult(true);
  formStatusSvc.sendAPI$.next();

  expect(spySave).toHaveBeenCalled();
  expect(spyOpenResume).toHaveBeenCalled();
});

it('should process Created + all marketplaces UpdatingCampaign via published path', () => {
  const route = routeWithResolved({
    error: null,
    campaignDetail: {
      campaignStatus: CarStatusTypes[CarStatusTypes.Created],
      campaignMarketplaces: [{ status: 'UpdatingCampaign' }, { status: 'UpdatingCampaign' }],
    },
    campaignModificationEntity: { images: [{}], leasingPrices: [], salePrices: [], loanPrices: [] }
  }, 1);

  const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);
  (comp as any)._formStatuses = new Map<TabType, boolean>([[TabType.Metadata, true]]);

  mapperSvc.mapDataToCampaignEdit.and.returnValue({ any: 'edit' });
  const OK = EnumStatusApiCall.OK;
  cmService.updateCampaignAllInfo.and.returnValue(of({
    campaign: { status: OK, message: 'ok' },
    images:  { status: OK, message: 'ok' },
    lease:   { status: OK, message: 'ok' },
    sale:    { status: OK, message: 'ok' },
    loan:    { status: OK, message: 'ok' },
  }));

  comp.ngOnInit();
  comp.setSubmitResult(true);
  formStatusSvc.sendAPI$.next();

  expect(dialog.open).toHaveBeenCalledWith(ResumeApiCallsDialogComponent, jasmine.any(Object));
});

it('should open "No data to store..." when edit mapping is null or images missing', () => {
  const route = routeWithResolved({
    error: null,
    campaignDetail: { draft: true, campaignStatus: CarStatusTypes[CarStatusTypes.Published] },
    campaignModificationEntity: { /* images undefined -> fuerza el else */ }
  }, 1);

  const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);
  const spyOpen = spyOn<any>(comp, 'openDialog').and.callThrough();
  (comp as any)._formStatuses = new Map<TabType, boolean>([[TabType.Metadata, true]]);

  // aunque devolvamos algo, al no haber images -> entra en else
  mapperSvc.mapDataToCampaignEdit.and.returnValue({ some: 'edit' });

  comp.ngOnInit();
  comp.setSubmitResult(true);
  formStatusSvc.sendAPI$.next();

  expect(spyOpen).toHaveBeenCalledWith('No data to store. Ask support for assistance');
});

it('resetCalls: clears specific tabs and resets all when no KO', () => {
  const route = routeWithResolved({ error: null }, 1);
  const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);

  (comp as any).resetCalls({
    campaign: { status: EnumStatusApiCall.OK, message: '' },
    images:   { status: EnumStatusApiCall.OK, message: '' },
    lease:    { status: EnumStatusApiCall.OK, message: '' },
    sale:     { status: EnumStatusApiCall.OK, message: '' },
    loan:     { status: EnumStatusApiCall.OK, message: '' },
  });

  expect(formStatusSvc.setFormStatuses).toHaveBeenCalledWith(TabType.Metadata, false);
  expect(formStatusSvc.setFormStatuses).toHaveBeenCalledWith(TabType.Images, false);
  expect(formStatusSvc.setFormStatuses).toHaveBeenCalledWith(TabType.LeasingPrices, false);
  expect(formStatusSvc.setFormStatuses).toHaveBeenCalledWith(TabType.SalePrices, false);
  expect(formStatusSvc.setFormStatuses).toHaveBeenCalledWith(TabType.LoanPrices, false);
  expect(formStatusSvc.resetFormStatuses).toHaveBeenCalled();
});

it('resetCalls: when there is a KO -> does not call resetFormStatuses', () => {
  const route = routeWithResolved({ error: null }, 1);
  const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);

  (comp as any).resetCalls({
    campaign: { status: EnumStatusApiCall.OK, message: '' },
    images:   { status: EnumStatusApiCall.KO, message: '' }, // KO presente
  });

  expect(formStatusSvc.setFormStatuses).toHaveBeenCalledWith(TabType.Metadata, false);
  expect(formStatusSvc.setFormStatuses).toHaveBeenCalledWith(TabType.Images, false);
  expect(formStatusSvc.resetFormStatuses).not.toHaveBeenCalled();
});

it('openResumeCallApiDialog: opens Resume dialog with details built', () => {
  const route = routeWithResolved({ error: null }, 1);
  const comp = new TestGlobal(dialog, formStatusSvc, cmService, mapperSvc, route, datePipe, TabType.Metadata, 1, auth);

  (comp as any).openResumeCallApiDialog({
    campaign: { status: EnumStatusApiCall.KO, message: 'bad' }
  });

  expect(dialog.open).toHaveBeenCalledWith(ResumeApiCallsDialogComponent, jasmine.any(Object));
});
