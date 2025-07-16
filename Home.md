Necesito que me ayudes a solucionar los tests. Cada vez me salen más errores y no sé qué tengo mal.

Tengo esto:

import { of } from 'rxjs';
import { CountryDelegationEmail } from './countryDelegationEmail';
import { CountryDelegationEmailComponent } from './countryDelegationEmail.component';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { ActivatedRoute, Router } from '@angular/router';
import { CountryDelegationEmailService } from './countryDelegationEmail.service';
import { HttpClientTestingModule, provideHttpClientTesting } from '@angular/common/http/testing';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { MSALInstanceFactory, MSALGuardConfigFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';

fdescribe('CountryDelegationEmailComponent logic', () => {
  let component: CountryDelegationEmailComponent;
  let fixture: ComponentFixture<CountryDelegationEmailComponent>;
  let mockRouter: any;
  let mockService: any;
  let router: Router;

  beforeEach(() => {
    mockRouter = jasmine.createSpyObj(['navigate']);
    mockService = jasmine.createSpyObj(['deleteTemplate', 'createCountryDelegation', 'getEmailTypes']);
    router = jasmine.createSpyObj('Router', ['navigate']);
    mockService.getEmailTypes.and.returnValue(of([]));

    component = new CountryDelegationEmailComponent(
      {} as any, // route
      mockRouter,
      mockService,
      {} as any, // ownersService
      {} as any // dialog
    );

    component.ownerCode = 'ES';
    component.countryDelegationId = '5';
    component.emailTypesList = [{ code: 'CONFIRM', description: 'Confirm Email' }];

    TestBed.configureTestingModule({
      declarations: [CountryDelegationEmailComponent],
      imports: [HttpClientTestingModule],
      providers: [
        MsalService,
        {
          provide: ActivatedRoute,
          useValue: {
            parent: {
              data: of({ resolvedData: { campaignDetail: {}, allDataModel: { countryDelegationEmailModel: { id: 1 } }, error: null } })
            }
          }
        },
        {
          provide: Router,
          useValue: router
        },
        {
          provide: MSAL_INSTANCE,
          useFactory: MSALInstanceFactory,
        },
        {
          provide: MSAL_GUARD_CONFIG,
          useFactory: MSALGuardConfigFactory,
        },
        {
          provide: MSAL_INTERCEPTOR_CONFIG,
          useFactory: MSALInterceptorConfigFactory,
        },
        provideHttpClient(withInterceptorsFromDi()),
        provideHttpClientTesting(),
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(CountryDelegationEmailComponent);
    component = fixture.componentInstance;

    fixture.detectChanges();
  });

  it('should navigate back on onClickBack', () => {
    component.onClickBack();
    expect(mockRouter.navigate).toHaveBeenCalledWith(['owners', 'ES', 'countryDelegations', '5']);
  });

  it('should return email type description', () => {
    const result = component.getEmailTypeDescription('CONFIRM');
    expect(result).toBe('Confirm Email');
  });

  it('should return empty string if code not found in getEmailTypeDescription', () => {
    const result = component.getEmailTypeDescription('NOTFOUND');
    expect(result).toBe('');
  });

  it('should show dialog when template not found in onTemplateDelete', () => {
    spyOn(window, 'confirm').and.returnValue(true);
    spyOn(component as any, 'openDialog');
    component.model = new CountryDelegationEmail();
    mockService.deleteTemplate.and.returnValue(of({}));

    component.onTemplateDelete(99);

    expect((component as any).openDialog).toHaveBeenCalledWith('Element was not found');
  });

  it('should call createCountryDelegation on submit if no model.id', () => {
    component.model = new CountryDelegationEmail('ES');
    spyOn(component as any, 'onSaveComplete');
    spyOn(component as any, 'loadInfo');
    mockService.createCountryDelegation.and.returnValue(of(new CountryDelegationEmail('ES')));

    component.onSubmit();

    expect(mockService.createCountryDelegation).toHaveBeenCalled();
    expect((component as any).onSaveComplete).toHaveBeenCalled();
    expect((component as any).loadInfo).toHaveBeenCalled();
  });

  it('should set initial values in ngOnInit', () => {
    const mockRoute = {
      parent: { data: of({}) },
      snapshot: {
        paramMap: {
          get: (key: string) => {
            if (key === 'id') return '123';
            if (key === 'code') return 'ES';
            return '';
          }
        }
      },
      queryParams: of({ cdName: 'Test' })
    };

    const mockService = jasmine.createSpyObj('CountryDelegationEmailService', ['getEmailTypes']);
    mockService.getEmailTypes.and.returnValue(of([]));

    TestBed.overrideProvider(ActivatedRoute, { useValue: mockRoute });
    TestBed.overrideProvider(CountryDelegationEmailService, { useValue: mockService });

    const fixture = TestBed.createComponent(CountryDelegationEmailComponent);
    const component = fixture.componentInstance;
    spyOn(component as any, 'loadInfo'); // private method
    fixture.detectChanges();

    expect(component.countryDelegationId).toBe('123');
    expect(component.ownerCode).toBe('ES');
    expect(component.countryDelegationName).toBe('Test');
    expect(component.orderBy).toBe('Id');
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
    const mockOwnersService = {
      countries$: of([{ code: 'ES', name: 'Spain' }]),
      onOwnerChange: jasmine.createSpy('onOwnerChange'),
      onCountryChanged: jasmine.createSpy('onCountryChanged')
    };

    // Inject mock to private porperty
    // @ts-ignore
    component['ownersService'] = mockOwnersService;
    component.ownerCode = 'ES';

    // Call private method
    (component as any).getCountries();

    expect(component.countryId).toBe('ES');
    expect(mockOwnersService.onCountryChanged).toHaveBeenCalledWith('ES', [{ code: 'ES', name: 'Spain' }]);
    expect(mockOwnersService.onOwnerChange).toHaveBeenCalledWith('ES');
  });

  it('should navigate to create template on onTemplateCreate', () => {
    component.ownerCode = 'ES';
    component.countryDelegationId = '123';

    const routerSpy = spyOn(component['router'], 'navigate');

    component.onTemplateCreate();

    expect(routerSpy).toHaveBeenCalledWith(['owners', 'ES', 'countryDelegationEmailWizard', '123', 0]);
  });

  it('should navigate to edit template on onTemplateEdit', () => {
    component.ownerCode = 'ES';
    component.countryDelegationId = '123';

    component.onTemplateEdit(99);

    expect(router.navigate).toHaveBeenCalledWith(['owners', 'ES', 'countryDelegationEmailWizard', '123', 99]);
  });

});


Y me da todos estos errores:

[CountryDelegationEmailComponent logic](http://localhost:9876/context.html?spec=CountryDelegationEmailComponent%20logic) > [should navigate to create template on onTemplateCreate](http://localhost:9876/context.html?spec=CountryDelegationEmailComponent%20logic%20should%20navigate%20to%20create%20template%20on%20onTemplateCreate)
Error: <spyOn> : navigate has already been spied upon
Usage: spyOn(<object>, <methodName>)
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/owners/countryDelegationEmails/countryDelegationEmail.component.spec.ts:240:23)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
[CountryDelegationEmailComponent logic](http://localhost:9876/context.html?spec=CountryDelegationEmailComponent%20logic) > [should navigate back on onClickBack](http://localhost:9876/context.html?spec=CountryDelegationEmailComponent%20logic%20should%20navigate%20back%20on%20onClickBack)
Expected spy unknown.navigate to have been called with:
  [ [ 'owners', 'ES', 'countryDelegations', '5' ] ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/owners/countryDelegationEmails/countryDelegationEmail.component.spec.ts:79:33)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[CountryDelegationEmailComponent logic](http://localhost:9876/context.html?spec=CountryDelegationEmailComponent%20logic) > [should set initial values in ngOnInit](http://localhost:9876/context.html?spec=CountryDelegationEmailComponent%20logic%20should%20set%20initial%20values%20in%20ngOnInit)
Error: Cannot override provider when the test module has already been instantiated. Make sure you are not using `inject` before `overrideProvider`.
    at TestBedImpl.assertNotInstantiated (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:2077:19)
    at TestBedImpl.overrideProvider (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:2018:14)
    at TestBedImpl.overrideProvider (http://localhost:9876/_karma_webpack_/webpack:/node_modules/@angular/core/fesm2022/testing.mjs:1824:37)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/owners/countryDelegationEmails/countryDelegationEmail.component.spec.ts:134:13)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
[CountryDelegationEmailComponent logic](http://localhost:9876/context.html?spec=CountryDelegationEmailComponent%20logic) > [should call createCountryDelegation on submit if no model.id](http://localhost:9876/context.html?spec=CountryDelegationEmailComponent%20logic%20should%20call%20createCountryDelegation%20on%20submit%20if%20no%20model.id)
Expected spy unknown.createCountryDelegation to have been called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/owners/countryDelegationEmails/countryDelegationEmail.component.spec.ts:111:49)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected spy onSaveComplete to have been called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/owners/countryDelegationEmails/countryDelegationEmail.component.spec.ts:112:47)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
Expected spy loadInfo to have been called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/owners/countryDelegationEmails/countryDelegationEmail.component.spec.ts:113:41)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[CountryDelegationEmailComponent logic](http://localhost:9876/context.html?spec=CountryDelegationEmailComponent%20logic) > [should show dialog when template not found in onTemplateDelete](http://localhost:9876/context.html?spec=CountryDelegationEmailComponent%20logic%20should%20show%20dialog%20when%20template%20not%20found%20in%20onTemplateDelete)
Expected spy openDialog to have been called with:
  [ 'Element was not found' ]
but it was never called.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/owners/countryDelegationEmails/countryDelegationEmail.component.spec.ts:100:43)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
[CountryDelegationEmailComponent logic](http://localhost:9876/context.html?spec=CountryDelegationEmailComponent%20logic) > [should return email type description](http://localhost:9876/context.html?spec=CountryDelegationEmailComponent%20logic%20should%20return%20email%20type%20description)
Expected '' to be 'Confirm Email'.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/owners/countryDelegationEmails/countryDelegationEmail.component.spec.ts:84:20)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)

Me pasas los tests corregidos?