import { ComponentFixture, TestBed } from '@angular/core/testing';
import { ActivatedRoute, Router } from '@angular/router';
import { of } from 'rxjs';
import { CountryDelegationEmailComponent } from './countryDelegationEmail.component';
import { CountryDelegationEmailService } from './countryDelegationEmail.service';
import { CountryDelegationEmail } from './countryDelegationEmail';
import { HttpClientTestingModule } from '@angular/common/http/testing';
import { MSALInstanceFactory, MSALGuardConfigFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { MsalService, MSAL_GUARD_CONFIG, MSAL_INSTANCE, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { EmailType } from './countryDelegationEmail';

describe('CountryDelegationEmailComponent logic', () => {
  let component: CountryDelegationEmailComponent;
  let fixture: ComponentFixture<CountryDelegationEmailComponent>;
  let routerSpy: jasmine.SpyObj<Router>;
  let serviceSpy: jasmine.SpyObj<CountryDelegationEmailService>;

  beforeEach(async () => {
    routerSpy = jasmine.createSpyObj('Router', ['navigate']);
    serviceSpy = jasmine.createSpyObj('CountryDelegationEmailService', [
      'deleteTemplate',
      'createCountryDelegation',
      'getEmailTypes'
    ]);
    serviceSpy.getEmailTypes.and.returnValue(of([]));

    await TestBed.configureTestingModule({
      declarations: [CountryDelegationEmailComponent],
      imports: [HttpClientTestingModule],
      providers: [
        { provide: Router, useValue: routerSpy },
        { provide: CountryDelegationEmailService, useValue: serviceSpy },
        {
          provide: ActivatedRoute,
          useValue: {
            parent: {
              data: of({ resolvedData: { campaignDetail: {}, allDataModel: { countryDelegationEmailModel: { id: 1 } }, error: null } })
            },
            snapshot: {
              paramMap: {
                get: (key: string) => {
                  if (key === 'id') return '123';
                  if (key === 'code') return 'ES';
                  return '';
                }
              }
            },
            queryParams: of({ cdName: 'TestName' })
          }
        },
        { provide: MSAL_INSTANCE, useFactory: MSALInstanceFactory },
        { provide: MSAL_GUARD_CONFIG, useFactory: MSALGuardConfigFactory },
        { provide: MSAL_INTERCEPTOR_CONFIG, useFactory: MSALInterceptorConfigFactory },
        MsalService
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(CountryDelegationEmailComponent);
    component = fixture.componentInstance;
    component.ownerCode = 'ES';
    component.countryDelegationId = '123';
    component.emailTypesList = [
      { code: 'CONFIRM', description: 'Confirm Email' } as EmailType
    ];
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should navigate back on onClickBack', () => {
    component.onClickBack();
    expect(routerSpy.navigate).toHaveBeenCalledWith(['owners', 'ES', 'countryDelegations', '123']);
  });

  it('should return email type description', () => {
    const result = component.getEmailTypeDescription('CONFIRM');
    expect(result).toBe('Confirm Email');
  });

  it('should return empty string if code not found in getEmailTypeDescription', () => {
    const result = component.getEmailTypeDescription('NOTFOUND');
    expect(result).toBe('');
  });

  it('should call createCountryDelegation on submit if no model.id', () => {
    component.model = new CountryDelegationEmail('ES');
    spyOn(component as any, 'onSaveComplete');
    spyOn(component as any, 'loadInfo');
    serviceSpy.createCountryDelegation.and.returnValue(of(new CountryDelegationEmail('ES')));

    component.onSubmit();

    expect(serviceSpy.createCountryDelegation).toHaveBeenCalled();
    expect((component as any).onSaveComplete).toHaveBeenCalled();
    expect((component as any).loadInfo).toHaveBeenCalled();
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
    expect((component as any).loadInfo).toHaveBeenCalled();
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

  it('should navigate to create template on onTemplateCreate', () => {
    component.onTemplateCreate();
    expect(routerSpy.navigate).toHaveBeenCalledWith(['owners', 'ES', 'countryDelegationEmailWizard', '123', 0]);
  });

  it('should navigate to edit template on onTemplateEdit', () => {
    component.onTemplateEdit(99);
    expect(routerSpy.navigate).toHaveBeenCalledWith(['owners', 'ES', 'countryDelegationEmailWizard', '123', 99]);
  });
});
