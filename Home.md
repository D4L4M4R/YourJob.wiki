Ahora de este necesito cubrir el 80%:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { FormArray, FormBuilder, FormGroup } from '@angular/forms';
import { ActivatedRoute, Router } from '@angular/router';
import { Subscription } from 'rxjs';
import { COMMA, ENTER } from '@angular/cdk/keycodes';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { ComponentBase } from 'src/app/core/componentBase';
import { MatDialog } from '@angular/material/dialog';
import { CountryDelegationEmailService } from '../../countryDelegationEmail.service';
import { AllDataModel, Template, EmailType, EmailTemplate, TemplateVariable, TemplateVariableForm, TemplateDataType } from '../../countryDelegationEmail';
import { MailTypes } from 'src/app/enums/enumMailTypes';

@Component({
  selector: 'pm-countryDelegationEmail-wizard',
  templateUrl: './manage-countryDelegationEmail-wizard.component.html',
})

export class ManageCountryDelegationEmailWizardComponent extends ComponentBase implements OnInit, OnDestroy {


  sub: Subscription | undefined;
  saveUpdateSub: Subscription | undefined;
  templatesSub: Subscription | undefined;
  variablesFieldSub: Subscription | undefined;
  variablesTemplateSub: Subscription | undefined;
  emailTypesSub: Subscription | undefined;
  allDataModel: AllDataModel | undefined;
  variablesFieldList: string[] = [];
  manageForm!: FormGroup;
  templatesList: Template[] = [];
  emailTypesList: EmailType[] = [];
  readonly separatorKeysCodes: number[] = [ENTER, COMMA];

  constructor(private router: Router,
    private route: ActivatedRoute,
    private fb: FormBuilder, dialog: MatDialog,
    private service: CountryDelegationEmailService) {
      super(dialog);
  }

  ngAfterViewInit() {
    setTimeout(() => {
      this.service.stepCriteriaChanged("2");
    });
  }

  ngOnInit(): void {
    this.sub = this.route.parent!.data.subscribe(data => {
      this.allDataModel = data['resolvedData'].allDataModel;

      if (this.allDataModel?.countryDelegationEmailModel?.id == undefined) {
        this.router.navigate(['owners'])
      }

      this.templatesSub = this.service.getTemplates(this.allDataModel!.countryDelegationEmailModel!.id!).subscribe(
        {
          next: templates => {
            this.templatesList = <Template[]>templates;
            this.templatesList = this.templatesList.sort((a,b) => a.name!.localeCompare(b.name!));
          },
          error: (error: EntityTrackerError) => this.onSaveError(error)
        }
      );
      this.emailTypesSub = this.service.getEmailTypes().subscribe(
        {
          next: emailTypes => {
            this.emailTypesList = <EmailType[]>emailTypes;
          },
          error: (error: EntityTrackerError) => this.onSaveError(error)
        }
      );
      this.variablesFieldSub = this.service.getFieldVariables().subscribe(
        {
          next: variablesField => {
            this.variablesFieldList = <string[]>variablesField;
          },
          error: (error: EntityTrackerError) => this.onSaveError(error)
        }
      );
      if(!this.allDataModel!.templateConfig?.variables || this.allDataModel!.templateConfig?.variableList.length==0){
        this.variablesTemplateSub = this.service.getTemplateVariables(this.allDataModel!.countryDelegationEmailModel!.id!,+this.allDataModel!.templateConfig!.templateId!).subscribe(
          {
            next: variables => {
              this.allDataModel!.templateConfig!.variableList = [];
              let variablesList = <string[]>variables;
              variablesList.forEach(x=> {
                let newVariable = new TemplateVariable();
                newVariable.Text = x;
                this.allDataModel!.templateConfig!.variableList.push(newVariable);
              });
              this.fillForm();
            },
            error: (error: EntityTrackerError) => this.onSaveError(error)
          }
        );
      }

    });

    this.initReactiveForm();
    this.fillForm();
  }

  initReactiveForm() {
    this.manageForm = this.fb.group(
      {
        variablesFields: this.fb.array([this.buildVariable(this.service.emptyTemplateVariable())])
      }
    )
  }

  buildVariable(templateVariableCreateFields: TemplateVariable): FormGroup {
    return this.fb.group({
      value: [templateVariableCreateFields.Value],
      text: [templateVariableCreateFields.Text],
      typeDataTemplate: [templateVariableCreateFields.TypeDataTemplate==undefined ? TemplateDataType.Text : templateVariableCreateFields.TypeDataTemplate],
      replaces: [templateVariableCreateFields.Replaces],
    });
  }

  fillForm() {
    this.manageForm.setControl('variablesFields', this.fb.array(this.buildTemplateVariableFieldsFromList(this.allDataModel?.templateConfig?.variableList??[])));
  }

  buildTemplateVariableFieldsFromList(templateVariables: TemplateVariable[]): FormGroup[] {
    let formGroups: FormGroup[] = [];

    if (templateVariables) {
      templateVariables.forEach(text => {
        formGroups.push(this.buildVariable(text));
      });
    };
    return formGroups;
  }

  get VariablesArray(): FormArray {
    return this.manageForm.get('variablesFields') as FormArray;
  }

  getVariablesFormGroupControls(i: number) {
    let templateFields = this.VariablesArray.at(i) as FormArray;
    let templateVariableFields = templateFields.get('templateVariableFields') as FormArray;
    let controls = templateVariableFields.controls;

    return controls;
  }

  onClickBack() {
    this.router.navigate(['owners',this.allDataModel!.countryDelegationEmailModel?.ownerCountrySource,'countryDelegationEmailWizard',this.allDataModel?.templateConfig!.countryDelegationEmailId,this.allDataModel?.templateConfig!.Id,"edit"]);
  }

  onSubmit() {
    let updatedTemplateWithVariables = this.CopyFormToAllDataModel();
    this.saveUpdateSub = this.service.updateEmailTemplate(updatedTemplateWithVariables).subscribe(
      {
        next : (data : EmailTemplate | EntityTrackerError) => this.onSaveComplete(),
        error : (error : EntityTrackerError) => this.onSaveError(error)
      }
    );
  }

  onSaveComplete() {
    this.openDialog(`Template saved correctly`);
    this.router.navigate(['owners',this.allDataModel!.countryDelegationEmailModel?.ownerCountrySource,'countryDelegationEmailWizard',this.allDataModel?.templateConfig!.countryDelegationEmailId,this.allDataModel?.templateConfig!.Id,"result"]);
  }

  CopyFormToAllDataModel(): EmailTemplate {
    let emailTemplate = this.allDataModel!.templateConfig!;
    emailTemplate.variableList = [];
    let formValues: TemplateVariableForm[] = [];
    formValues = this.manageForm.value['variablesFields'];

    formValues.forEach((item, index) => {
      let variable = new TemplateVariable();
      variable.TypeDataTemplate = item.typeDataTemplate;
      variable.Text = item.text;
      variable.Replaces = item.replaces;
      variable.Value = item.value;
      emailTemplate.variableList.push(variable);
    });
    emailTemplate.variables = JSON.stringify(emailTemplate.variableList);
    this.allDataModel!.templateConfig!.variableList = emailTemplate.variableList;
    this.allDataModel!.templateConfig!.variables = emailTemplate.variables;
    this.allDataModel!.countryDelegationEmailModel!.emailTemplateConfig!.results[0].variableList = emailTemplate.variableList;
    this.allDataModel!.countryDelegationEmailModel!.emailTemplateConfig!.results[0].variables = emailTemplate.variables;

    return emailTemplate;
  }

  getFormGroup(control:any) : FormGroup
  {
      return control as FormGroup;
  }

  getEmailTypeDescription(code:MailTypes|undefined):string{
    if(code){
      let emailType = this.emailTypesList.filter(x => x.code == code.toString());
      if(emailType && emailType.length>0){
        return emailType[0]!.description??'';
      }
    }
    return '';
  }

  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.saveUpdateSub)
      this.saveUpdateSub.unsubscribe();
    if(this.templatesSub)
      this.templatesSub.unsubscribe();
    if(this.emailTypesSub)
      this.emailTypesSub.unsubscribe();
    if(this.variablesFieldSub)
      this.variablesFieldSub.unsubscribe();
    if(this.variablesTemplateSub)
      this.variablesTemplateSub.unsubscribe();
  }
}


Tengo esto:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { ManageCountryDelegationEmailWizardComponent } from './manage-countryDelegationEmail-wizard.component';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
import { CountryDelegationEmailService } from '../../countryDelegationEmail.service';
import { TemplateVariable } from '../../countryDelegationEmail';

describe('ManageCountryDelegationEmailWizardComponent', () => {
  let component: ManageCountryDelegationEmailWizardComponent;
  let fixture: ComponentFixture<ManageCountryDelegationEmailWizardComponent>;

  beforeEach(async () => {
    let mockService = jasmine.createSpyObj(['getTemplates','getEmailTypes','getFieldVariables','emptyTemplateVariable']);  
    mockService.getTemplates.and.returnValue(of({}));
    mockService.getEmailTypes.and.returnValue(of({}));
    mockService.getFieldVariables.and.returnValue(of({}));
    mockService.emptyTemplateVariable.and.returnValue(of(new TemplateVariable() ));

    await TestBed.configureTestingModule({
      declarations: [ ManageCountryDelegationEmailWizardComponent ],
      imports:[FormsModule, ReactiveFormsModule],
      providers: [ 
        DatePipe,     
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => 'mockMarketplaceId' }),
            parent: {
                  data: of({resolvedData:{ allDataModel: { templateConfig: {Id:1,countryDelegationEmailId:1,results:[{variables:''}],variableList:[]}, error: null } }})
            }
          }
        },
        {
            provide: CountryDelegationEmailService, useValue: mockService
        },
        
        MsalService,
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
    })
    .compileComponents();

    fixture = TestBed.createComponent(ManageCountryDelegationEmailWizardComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });  
});
