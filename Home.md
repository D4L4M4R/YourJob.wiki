
Ahora este:


import { Component, OnInit } from '@angular/core';
import { FormArray, FormBuilder, FormGroup, Validators } from '@angular/forms';
import { Subscription } from 'rxjs';
import { MatDialog } from '@angular/material/dialog';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { ActivatedRoute, Router } from '@angular/router';
import { ComponentBase } from "src/app/core/componentBase";
import { I18nModel, Resource } from '../resource';
import { ResourcesService } from '../resources.service';

@Component({
  selector: 'pm-resource',
  templateUrl: './resource.component.html'  
})
export class ResourceComponent extends ComponentBase implements OnInit {
  pageTitle : string = 'Resource';
  resource : Resource | undefined;
  sub: Subscription | undefined;
  sub2: Subscription | undefined;
  sub3: Subscription | undefined;
  sub4: Subscription | undefined;
  resourceForm!: FormGroup;
  errorMessage: any;
  isNew=false;
  id=''

  constructor( dialog: MatDialog, private fb:FormBuilder, private service:ResourcesService,
    private route: ActivatedRoute, private router : Router) { super(dialog);}


  ngOnInit(): void {
    this.initReactiveForm();   
    this.sub = this.route.paramMap.subscribe(
      params => {
        this.id = params.get('id')??'';
        if(!this.id || this.id===''|| this.id==='0'){
          this.isNew=true;
        }else{
          this.isNew = false;
        }
        //Guard in place never null
        this.getResource(this.id!);
      }
    );    
  }  
  get isDirty(): boolean {
    return this.resourceForm.dirty;
}
  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.sub2)
      this.sub2.unsubscribe();
    if (this.sub3)
      this.sub3.unsubscribe();    
  }
  initReactiveForm() {
    this.resourceForm = this.fb.group(
      {
        id: '',
        languages : this.fb.array([this.buildLanguage()]),
      }
    )
    this.setValidations();
  }
  setValidations(): void {
    const id = this.resourceForm.get('id');
    id?.setValidators(Validators.required);
    if (this.isNew) {
      this.resourceForm.controls['languages'].reset();
    }
    else {
      this.resourceForm.controls['languages'] = this.buildLanguage();
    }
    id?.updateValueAndValidity();
    this.resourceForm.controls['languages']?.updateValueAndValidity();
  }

  onLanguageDeleted(index: number) {
    this.removeLanguage(index);
  }

  buildLanguage(description:string = '',locale:string='',extendedDescription:string=''): FormGroup
  {
      return this.fb.group({
        description: [description, Validators.required],
        locale: [locale, Validators.required] ,
        extendedDescription: [extendedDescription]
      });
  }
  addLanguage(): void {
    this.resourceLanguages.push(this.buildLanguage());
  }
  private removeLanguage(index:number):void
  {
    this.resourceLanguages.removeAt(index);
  }
  get resourceLanguages(): FormArray {
    return this.resourceForm.get('languages') as FormArray;
  }   
  getFormGroup(control:any) : FormGroup
  {
      return control as FormGroup;
  }
  onSubmit() {
    if(this.resourceForm.valid)
    {
      let resource = new Resource(
        this.resource!.id==''?'0':this.resource!.id,
        []
        );
        
      let languages = this.resourceForm.value['languages'];
      if(languages && languages.length>0)
      {
        languages.forEach((language: {  extendedDescription: string; description: string; locale: string; }) => {
          resource.i18nitems.push(new I18nModel(language.extendedDescription, language.description, language.locale));
        });
      }
      const p = { ...this.resource, ...resource };
      if(this.resource!.id === "" || this.resource!.id === "0")
      {
        this.sub2 = this.service.saveResource(p).subscribe(
          {
            next : (data : Resource | EntityTrackerError) => this.onSaveComplete(<Resource>data),
            error : (error : EntityTrackerError) => this.onSaveError(error)
          }
        );
      }
      else
      {
        //Original Code
        p.id = this.resource!.id;
        this.service.updateResource(p).subscribe(
          {
            next : (data : Resource | EntityTrackerError) => this.onSaveComplete(<Resource>data),
            error : (error : EntityTrackerError) => this.onSaveError(error)
          }
        );
      }
    }
    else
    {
      this.openDialog('Review the required parameters');
    }
    
  }  
  getResource(id:string) {
    this.sub3 = this.service.getResourceDetail(id)
    .subscribe(
      {
        next : (resource) => this.displayResource(<Resource>resource),
        error : (error : EntityTrackerError) => this.onSaveError(error)
      }
    );
  }
  displayResource(resource: Resource): void {
    if (this.resourceForm) {
      this.resourceForm.reset();
    }
    this.resource = resource;

    if (this.resource.id === '0' || this.resource.id === '') {
      this.pageTitle = 'Add Resource';
    } else {
      this.pageTitle = `Edit Resource: ${this.resource.id}`;
    }

    // Update the data on the form -> reset to manage the disabled
    this.resourceForm.reset({
       id : this.resource.id,
      });
    this.resourceForm.setControl('languages', this.fb.array(this.buildLanguagesFromResource(this.resource.i18nitems)));
  }
  buildLanguagesFromResource(language: I18nModel[]): FormGroup[] {
    let formGroups:FormGroup[] = [];
    if(language && language.length>0)
    {
      language.forEach(x=> {formGroups.push(this.buildLanguage( x.description, x.locale, x.extendedDescription));})        
    }else{
      formGroups.push(this.buildLanguage('','',''));
    }      
    return formGroups;
  }

  onSaveComplete(data:Resource) {
    this.resourceForm.reset();
    this.router.navigate(['/resources']);
    this.openDialog(`Resource ${this.resource?.id} saved correctly`);
  }
}



Tengo esto:




import { ComponentFixture, TestBed, fakeAsync } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { ResourceComponent } from './resource.component';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
import { ResourcesService } from '../resources.service';

describe('ResourceComponent', () => {
  let component: ResourceComponent;
  let fixture: ComponentFixture<ResourceComponent>;

  beforeEach(async () => {
    let mockService = jasmine.createSpyObj(['getResourceDetail']);  
    mockService.getResourceDetail.and.returnValue(of({}));
    await TestBed.configureTestingModule({
      declarations: [ ResourceComponent ],
      imports:[FormsModule, ReactiveFormsModule],
      providers: [ 
        DatePipe,     
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => 'mockMarketplaceId' }),
            parent: {
              parent: {
                parent: {
                  data: of({ resolvedData: { campaignDetail: {}, error: null } })
                }
              }
            }
          }
        },
        {
          provide: ResourcesService, useValue: mockService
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

    fixture = TestBed.createComponent(ResourceComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });  
});
