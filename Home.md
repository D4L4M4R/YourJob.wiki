De aquí necesito cubrir el 80%:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { ActivatedRoute, Router } from '@angular/router';
import { Subscription } from 'rxjs';
import { ComponentBase } from 'src/app/core/componentBase';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { Country } from 'src/app/shared/owners/owner';
import { OwnersService } from 'src/app/shared/owners/owners.service';
import { AllDataModel, EmailTemplate, EmailType, Template, TemplateVariable } from '../../countryDelegationEmail';
import { CountryDelegationEmailService } from '../../countryDelegationEmail.service';

@Component({
  selector: 'pm-countryDelegationEmail-wizard',
  templateUrl: './editCountryDelegationEmail-wizard.component.html',
})
export class EditCountryDelegationEmailWizardComponent extends ComponentBase implements OnInit, OnDestroy {
  sub: Subscription | undefined;
  saveSub: Subscription | undefined;
  subCountries: Subscription | undefined;
  templatesSub: Subscription | undefined;
  emailTypesSub: Subscription | undefined;
  allDataModel: AllDataModel | undefined;

  constructor(private route: ActivatedRoute,
    private router: Router,
    private service: CountryDelegationEmailService,
    dialog: MatDialog,
    private ownersService: OwnersService,
    private fb: FormBuilder, ) {
    super(dialog);
  }

public templateForm!: FormGroup;
public templateId: string|undefined;
public subject: string|undefined;
public toMail: string|undefined;
public ccMail: string|undefined;
public ccoMail: string|undefined;
public blobStorage: string|undefined;
public enable: boolean = false;
public toName: string|undefined;
public codeEmail: string|undefined;
public countryDelegationEmailExistsPreviously = false;
templatesList: Template[] = [];
emailTypesList: EmailType[] = [];
countryId: string = '';
ownerCode: string='';
loadingCountries=true;

  ngAfterViewInit() {
    setTimeout(() => {
      this.service.stepCriteriaChanged("1");
    });
  }

  ngOnInit(): void {
    this.getCountries();
    this.sub = this.route.parent!.data.subscribe(data => {
      this.allDataModel = data['resolvedData'].allDataModel;

      if (!this.allDataModel) {
        this.router.navigate(['/owners'])
      }
      else {
        if(this.allDataModel.countryDelegationEmailModel?.ownerCountrySource)
        {
          this.ownerCode = this.allDataModel.countryDelegationEmailModel?.ownerCountrySource;
          this.ownersService.onOwnerChange(this.ownerCode);   

          if(this.allDataModel!.templateConfig){
            this.countryDelegationEmailExistsPreviously = true;
            this.initReactive(this.allDataModel.templateConfig);
          }
          else{
              this.countryDelegationEmailExistsPreviously = false;
              this.initReactive(this.service.emptyTemplate());
          }
        }
        else {
          this.router.navigate(['/owners'])
        }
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
    });

  }
  private initReactive(templateFields: EmailTemplate) {
    this.templateForm = this.fb.group({
      templateId: [templateFields.templateId, Validators.required],
      subject: [templateFields.subject],
      toMail: [templateFields.toMail],
      ccMail: [templateFields.ccMail],
      ccoMail: [templateFields.ccoMail],
      blobStorage: [templateFields.blobStorage],
      enable: [templateFields.enable],
      toName: [templateFields.toName],
      owner: [templateFields.ownerCountrySource],
      country: [templateFields.countryCountrySource],
      code: [templateFields.code, Validators.required],
      emailTemplateVariables: this.fb.array([this.buildVariable(this.service.emptyTemplateVariable())])
    });
  }
  buildVariable(templateVariableCreateFields: TemplateVariable): FormGroup {
    return this.fb.group({
      value: [templateVariableCreateFields.Value],
      text: [templateVariableCreateFields.Text],
      typeDataTemplate: [templateVariableCreateFields.TypeDataTemplate],
      replaces: [templateVariableCreateFields.Replaces],
    });
  }
  onClickBack() {
    this.router.navigate(['owners',this.allDataModel!.searchCountryDelegationEmail!.owner,'countryDelegationsEmail',this.allDataModel!.searchCountryDelegationEmail!.id]);
  }

  onSubmit() {
    if(this.templateForm.valid)
    {
      let newTemplate = this.mapTemplate(this.templateForm);

      if(!newTemplate || !newTemplate.Id || newTemplate.Id===0){
        this.saveSub = this.service.createEmailTemplate(newTemplate).subscribe(
          {
            next : (data : EmailTemplate | EntityTrackerError) => this.onCreateComplete(<EmailTemplate>data),
            error : (error : EntityTrackerError) => this.onSaveError(error)
          }
        );
      }else{
        this.allDataModel!.templateConfig = newTemplate;
        this.onComplete()
      }
    }
  }

  onCreateComplete(data:EmailTemplate){
    this.allDataModel!.templateConfig = data;
    this.openDialog(`Email template saved correctly`);
    this.onComplete();
  }
  onComplete() {
    this.router.navigate(['owners',this.allDataModel!.countryDelegationEmailModel?.ownerCountrySource,'countryDelegationEmailWizard',this.allDataModel?.templateConfig!.countryDelegationEmailId,this.allDataModel?.templateConfig!.Id,"manage"]);
  }

  mapTemplate(template: any): EmailTemplate {

    let newTemplate = new EmailTemplate();
    newTemplate.templateId = this.templateForm.value['templateId'] ??'';
    newTemplate.templateName = this.templatesList.find(x=> x.id == newTemplate.templateId)?.name;
    newTemplate.subject = this.templateForm.value['subject'] ??'';
    newTemplate.toMail = this.templateForm.value['toMail'] ??'';
    newTemplate.ccMail = this.templateForm.value['ccMail'] ??'';
    newTemplate.ccoMail = this.templateForm.value['ccoMail'] ??'';
    newTemplate.blobStorage = this.templateForm.value['blobStorage'] ??'';
    newTemplate.enable = this.templateForm.value['enable'] ??'';
    newTemplate.toName = this.templateForm.value['toName'] ??'';
    newTemplate.code = this.templateForm.value['code'] ??'';
    newTemplate.Id = this.allDataModel?.templateConfig?.Id;
    newTemplate.countryDelegationEmailId = this.allDataModel!.countryDelegationEmailModel!.id!;
    newTemplate.variableList = this.allDataModel?.templateConfig?.variableList??[];
    newTemplate.variables = this.allDataModel?.templateConfig?.variables;
    if(this.countryId!=''){
      newTemplate.countryCountrySource = this.countryId;
      newTemplate.locale = this.countryId;
    }
    else{
      newTemplate.countryCountrySource = this.allDataModel?.templateConfig?.countryCountrySource;
      newTemplate.locale = this.allDataModel?.templateConfig?.countryCountrySource;;
    }
    newTemplate.ownerCountrySource = this.ownerCode;
    return <EmailTemplate>newTemplate;
  }
  getCountries() {
    this.subCountries = this.ownersService.countries$.subscribe(
      {
        next: (data: Country[] | EntityTrackerError) => {
          this.loadingCountries=false;
          let countries = <Country[]>data;
          if(countries.length===1 && !this.countryId)
          {
            this.countryId = countries[0].code;
          }
          if(this.countryId || countries)
          {
            //Send event to the country component to set the country in the combo
            this.ownersService.onCountryChanged(this.countryId,countries);
          }
        },
        error: (error: EntityTrackerError) => this.onLoadError(error)
      });    
      if(this.ownerCode)
        this.ownersService.onOwnerChange(this.ownerCode);  
  }
  onAssignCountry($event: string) {
    this.countryId = $event;
  }
  onNewCriteria(data: any) {
    if(data.countryId){
      this.countryId = data.countryId;
    }
  }
  onLoadError(error: EntityTrackerError): void {
    console.log(error);
    this.openDialog(error.friendlyMessage!);
  }
  ngOnDestroy(): void {
    if (this.saveSub)
      this.saveSub.unsubscribe();
    if (this.sub)
      this.sub.unsubscribe();
    if (this.subCountries)
      this.subCountries.unsubscribe();
    if (this.templatesSub)
      this.templatesSub.unsubscribe();
    if (this.emailTypesSub)
      this.emailTypesSub.unsubscribe();     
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
import { EditCountryDelegationEmailWizardComponent } from './edit-countryDelegationEmail-wizard.component';
import { OwnersService } from 'src/app/shared/owners/owners.service';
import { FormGroup } from '@angular/forms';

describe('EditCountryDelegationEmailWizardComponent', () => {
  let component: EditCountryDelegationEmailWizardComponent;
  let fixture: ComponentFixture<EditCountryDelegationEmailWizardComponent>;

  beforeEach(async () => {  
    let mockService = jasmine.createSpyObj(['getTemplates','getEmailTypes']);
    mockService.countries$ = of([]);   
    mockService.getTemplates.and.returnValue(of({}));
    mockService.getEmailTypes.and.returnValue(of({}));
    await TestBed.configureTestingModule({
      declarations: [ EditCountryDelegationEmailWizardComponent ],
      providers: [ 
        DatePipe,     
        {
          provide: ActivatedRoute,
          useValue: {
            parent: {
              data: of({ resolvedData: { campaignDetail: {}, allDataModel: {countryDelegationEmailModel:{id:1}}, error: null } })
            }
          }
        },
        {
          provide: OwnersService,
          useValue: mockService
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

    fixture = TestBed.createComponent(EditCountryDelegationEmailWizardComponent);
    component = fixture.componentInstance;
    component.templateForm = new FormGroup({});
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });  
});
