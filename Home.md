Ahora este:

import { Component, OnDestroy, OnInit, ViewChild } from '@angular/core';
import { NgForm } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { PageEvent } from '@angular/material/paginator';
import { ActivatedRoute, Router } from '@angular/router';
import { Subscription } from 'rxjs';
import { ComponentBase } from 'src/app/core/componentBase';
import { EntityTrackerError } from 'src/app/core/entityTrackerError';
import { Country } from 'src/app/shared/owners/owner';
import { OwnersService } from 'src/app/shared/owners/owners.service';
import { CountryDelegationEmail, EmailType } from './countryDelegationEmail';
import { CountryDelegationEmailService } from './countryDelegationEmail.service';

@Component({
  selector: 'pm-countryDelegationEmail',
  templateUrl: './countryDelegationEmail.component.html',
})
export class CountryDelegationEmailComponent extends ComponentBase implements OnInit, OnDestroy {
  @ViewChild('subForm', {static: true}) form: NgForm | undefined;
  sub: Subscription | undefined;
  sub2: Subscription | undefined;
  sub3: Subscription | undefined;
  saveSub: Subscription|undefined;
  sub4: Subscription|undefined;
  sub5: Subscription|undefined;
  sub6: Subscription|undefined;
  deleteSub:Subscription|undefined;
  subCountries: Subscription | undefined;
  templatesSub: Subscription | undefined;
  emailTypesSub: Subscription | undefined;
  page: number = 0;
  pageSize: number = 10;

  constructor(private route: ActivatedRoute,
    private router: Router,
    private service: CountryDelegationEmailService,
    private ownersService: OwnersService,
    dialog: MatDialog) {
      super(dialog);
     }

  public ownerCode: string|undefined;
  public countryDelegationId: string|undefined;
  public countryDelegationName: string|undefined;
  public model: CountryDelegationEmail|undefined;
  orderBy: string = '';
  countryId: string = '';
  loadingCountries=true;
  emailTypesList: EmailType[] = [];
  emailTypeFilter:string='';
  localeFilter:string='';

  ngOnInit(): void {

    this.getCountries();
    this.sub = this.route.parent!.data.subscribe(data => {
      this.countryDelegationId = String(this.route.snapshot.paramMap.get('id'));
      this.ownerCode = String(this.route.snapshot.paramMap.get('code'));
      this.sub6 = this.route.queryParams.subscribe(data => this.countryDelegationName = data["cdName"]);     
      this.loadInfo();
    });

    this.emailTypesSub = this.service.getEmailTypes().subscribe(
      {
        next: emailTypes => {
          this.emailTypesList = <EmailType[]>emailTypes;
        },
        error: (error: EntityTrackerError) => this.onSaveError(error)
      }
    );

    this.orderBy = "Id";
  }
  

  onTemplateCreate(){
    this.router.navigate(['owners',this.ownerCode,'countryDelegationEmailWizard',this.countryDelegationId,0]);
  }
  onTemplateEdit(id:number|undefined){
    this.router.navigate(['owners',this.ownerCode,'countryDelegationEmailWizard',this.countryDelegationId,id]);
  }
  onTemplateDelete(id:number|undefined=0){
    if (id === 0 || id === undefined){
      // Don't delete, it was never saved.
      this.router.navigate(['owners',this.ownerCode,'countryDelegations',this.countryDelegationId]);
    } else {
      if (confirm(`Really delete the email template: ${id}?`)) {
        this.deleteSub = this.service.deleteTemplate(id?.toString()).subscribe(
          {
            next : ()=> {
             
              let index = this.model?.emailTemplateConfig?.results?.findIndex(x=> x.Id == id);
              if(index!==undefined && index>-1)
              {
                var deleted = this.model!.emailTemplateConfig?.results!.splice(index, 1);
                if(deleted && deleted?.length>0)
                {
                  this.openDialog("Template "+deleted[0].Id+" deleted correctly");
                }
                this.loadInfo();
              }
              else
              {
                this.openDialog("Element was not found");
              }
              
            },
            error : (error : EntityTrackerError) => this.onSaveError(error)
          }
        );  
      }
    }

     
  }

  getEmailTypeDescription(code:string|undefined):string{
    if(code){
      let emailType = this.emailTypesList.filter(x => x.code == code);
      if(emailType && emailType.length>0){
        return emailType[0]!.description??'';
      }
    }
    return '';
  }
  
  onLoadError(error: EntityTrackerError): void {
    console.log(error);
    this.openDialog(error.friendlyMessage!);
  }
  onAssignCountry($event: string) {
    this.countryId = $event;
  }
  onClickBack() {

    this.router.navigate(['owners',this.ownerCode,'countryDelegations',this.countryDelegationId]);
  }
  onSubmit(){
    if(!this.model || !this.model!.id)
    {
      this.saveSub = this.service.createCountryDelegation(this.countryDelegationId!, this.model!).subscribe(
        {
          next : (data : CountryDelegationEmail | EntityTrackerError) => 
          {
            this.onSaveComplete(<CountryDelegationEmail>data);
            this.loadInfo();
          },
          error : (error : EntityTrackerError) => this.onSaveError(error)
        }
      );
    }
    else
    {
      this.saveSub = this.service.updateCountryDelegation(this.model!).subscribe(
        {
          next : (data : CountryDelegationEmail | EntityTrackerError) => 
          {
            this.onSaveComplete(<CountryDelegationEmail>data);
            this.loadInfo();
          },
          error : (error : EntityTrackerError) => this.onSaveError(error)
        }
      );
    }
  }
  onSaveComplete(data:CountryDelegationEmail) {
    this.model = data;
    this.openDialog(`Country delegation email saved correctly`);
  }

  onNewCriteria(data: any) {
    this.countryId = data.countryId;
    this.loadInfo();
  }
  onPaginateChange(event: PageEvent) {
    this.page = event.pageIndex;
    this.pageSize = event.pageSize;
    this.loadInfo();
  }
  onPerformSearch(){
    this.loadInfo();
  }
  ngOnDestroy(): void {
    if (this.sub)
    this.sub.unsubscribe();
    if (this.sub2)
    this.sub2.unsubscribe();
    if (this.sub3)
    this.sub3.unsubscribe();
    if (this.sub4)
    this.sub4.unsubscribe();
    if (this.sub5)
    this.sub5.unsubscribe();
    if (this.sub6)
    this.sub6.unsubscribe();
    if (this.deleteSub)
    this.deleteSub.unsubscribe();
    if (this.subCountries)
    this.subCountries.unsubscribe();
    if (this.templatesSub)
    this.templatesSub.unsubscribe();
    if (this.emailTypesSub)
    this.emailTypesSub.unsubscribe();
  }
  private getCountries() {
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
  private loadInfo() {   
    if (this.ownerCode && this.countryDelegationId && !isNaN(+this.countryDelegationId)) {
      this.sub4 = this.service.CallToSearch(+this.countryDelegationId!, null, this.orderBy, this.emailTypeFilter, this.localeFilter, this.countryId, this.page, this.pageSize).subscribe({
        next: cdEmail => {
          this.model = { ...cdEmail };
          if (cdEmail.ownerCountrySource)
            this.ownersService.onOwnerChange(cdEmail.ownerCountrySource);
        },
        error: err => {
          if (err.message = 'Not Found') {
            this.model = new CountryDelegationEmail(this.ownerCode!);
          } else {
            this.onSaveError(err);
          }
        }
      });
    }
  }
}


Esto es lo que tengo:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { CountryDelegationEmailComponent } from './countryDelegationEmail.component';
import { CountryDelegationEmailService } from './countryDelegationEmail.service';

describe('CountryDelegationEmailComponent', () => {
  let component: CountryDelegationEmailComponent;
  let fixture: ComponentFixture<CountryDelegationEmailComponent>;

  beforeEach(async () => {
    let mockService = jasmine.createSpyObj(['getEmailTypes']);  
    mockService.getEmailTypes.and.returnValue(of([]));

    await TestBed.configureTestingModule({
      declarations: [ CountryDelegationEmailComponent ],
      providers: [ 
        DatePipe,     
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => 'mockMarketplaceId' }),
            parent: {
              data: of({ resolvedData: { campaignDetail: {}, error: null } })
            },
            snapshot: {
              paramMap: { get: () => 'code' }
            },
            queryParams: of({cdName:{}}),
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

    fixture = TestBed.createComponent(CountryDelegationEmailComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });  
});
