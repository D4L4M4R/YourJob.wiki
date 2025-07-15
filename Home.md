import { ComponentFixture, TestBed } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute, Router } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { ManageCountryDelegationEmailWizardComponent } from './manage-countryDelegationEmail-wizard.component';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
import { CountryDelegationEmailService } from '../../countryDelegationEmail.service';
import { EmailTemplate, TemplateVariable, TemplateDataType } from '../../countryDelegationEmail';
import { RouterTestingModule } from '@angular/router/testing';

describe('ManageCountryDelegationEmailWizardComponent', () => {
  let component: ManageCountryDelegationEmailWizardComponent;
  let fixture: ComponentFixture<ManageCountryDelegationEmailWizardComponent>;
  let routerSpy = jasmine.createSpyObj('Router', ['navigate']);
  let mockService: jasmine.SpyObj<CountryDelegationEmailService>;

  beforeEach(async () => {
    mockService = jasmine.createSpyObj('CountryDelegationEmailService', [
      'getTemplates',
      'getEmailTypes',
      'getFieldVariables',
      'emptyTemplateVariable',
      'getTemplateVariables',
      'updateEmailTemplate',
      'stepCriteriaChanged'
    ]);

    mockService.getTemplates.and.returnValue(of([]));
    mockService.getEmailTypes.and.returnValue(of([]));
    mockService.getFieldVariables.and.returnValue(of([]));
    mockService.getTemplateVariables.and.returnValue(of([]));
    mockService.updateEmailTemplate.and.returnValue(of(new EmailTemplate()));
    mockService.emptyTemplateVariable.and.returnValue(new TemplateVariable());

    await TestBed.configureTestingModule({
      declarations: [ManageCountryDelegationEmailWizardComponent],
      imports: [FormsModule, ReactiveFormsModule, RouterTestingModule],
      providers: [
        DatePipe,
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => 'mockMarketplaceId' }),
            parent: {
              data: of({
                resolvedData: {
                  allDataModel: {
                    countryDelegationEmailModel: {
                      id: 1,
                      ownerCountrySource: 'ES',
                      emailTemplateConfig: { results: [{}] }
                    },
                    templateConfig: {
                      Id: 1,
                      templateId: 1,
                      variableList: [],
                      results: [{}],
                      countryDelegationEmailId: 1
                    }
                  }
                }
              })
            }
          }
        },
        { provide: Router, useValue: routerSpy },
        { provide: CountryDelegationEmailService, useValue: mockService },
        MsalService,
        { provide: MSAL_INSTANCE, useFactory: MSALInstanceFactory },
        { provide: MSAL_GUARD_CONFIG, useFactory: MSALGuardConfigFactory },
        { provide: MSAL_INTERCEPTOR_CONFIG, useFactory: MSALInterceptorConfigFactory },
        provideHttpClient(withInterceptorsFromDi()),
        provideHttpClientTesting(),
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(ManageCountryDelegationEmailWizardComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should navigate back onClickBack', () => {
    component.onClickBack();
    expect(routerSpy.navigate).toHaveBeenCalledWith([
      'owners',
      'ES',
      'countryDelegationEmailWizard',
      1,
      1,
      'edit'
    ]);
  });

  it('should navigate to result after onSaveComplete', () => {
    component.onSaveComplete();
    expect(routerSpy.navigate).toHaveBeenCalledWith([
      'owners',
      'ES',
      'countryDelegationEmailWizard',
      1,
      1,
      'result'
    ]);
  });

  it('should call updateEmailTemplate on submit', () => {
    spyOn(component as any, 'openDialog');
    component.onSubmit();
    expect(mockService.updateEmailTemplate).toHaveBeenCalled();
    expect((component as any).openDialog).toHaveBeenCalledWith('Template saved correctly');
  });

  it('should build and assign variables correctly in CopyFormToAllDataModel', () => {
    component.manageForm.setControl('variablesFields', component.fb.array([
      component.fb.group({
        text: ['VAR1'],
        value: ['VAL1'],
        replaces: ['XXX'],
        typeDataTemplate: [TemplateDataType.Text]
      })
    ]));

    const result = component.CopyFormToAllDataModel();
    expect(result.variableList.length).toBe(1);
    expect(result.variables).toContain('VAR1');
  });

  it('should return email type description if code exists', () => {
    component.emailTypesList = [{ code: 'SHIPPING', description: 'Shipping mail' }];
    const desc = component.getEmailTypeDescription('SHIPPING');
    expect(desc).toBe('Shipping mail');
  });

  it('should return empty string if code is not found', () => {
    const desc = component.getEmailTypeDescription('NON_EXISTENT');
    expect(desc).toBe('');
  });
});
