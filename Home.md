ownersServiceMock = jasmine.createSpyObj('OwnersService', ['getTemplates', 'getEmailTypes', 'onCountryChanged', 'onOwnerChange']);
ownersServiceMock.countries$ = of([]);