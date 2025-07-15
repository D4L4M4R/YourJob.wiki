https://www.msn.com/es-es/noticias/virales/la-clase-de-nataci%C3%B3n-de-un-grupo-de-peque%C3%B1os-perros-salchicha-con-manguitos-que-no-podr%C3%A1s-dejar-de-ver/vi-AA1tTwQi?ocid=socialshare#details

https://www.msn.com/es-es/entretenimiento/tv/pablo-motos-desolado-tras-la-tr%C3%A1gica-muerte-de-marta-jim%C3%A9nez-de-el-hormiguero-a-los-34-a%C3%B1os/ar-AA1Izj2R?ocid=entnewsntp&pc=U531&cvid=6875efb23fa44330b0f5c4f26d0c93ae&ei=12

De aquí:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { Subscription } from 'rxjs';
import { MatDialog } from '@angular/material/dialog';
import { CountryDelegationEmailService } from '../../countryDelegationEmail.service';
import { AllDataModel, CountryDelegationEmail, EmailTemplate } from '../../countryDelegationEmail';
import { TextResultCountryDelegationEmailWizardComponent } from './textPopUp-result-countryDelegationEmail-wizard.component';

@Component({
  selector: 'pm-countryDelegationEmail-wizard',
  templateUrl: './result-countryDelegationEmail-wizard.component.html',
})
export class ResultCountryDelegationEmailWizardComponent implements OnInit, OnDestroy {

  sub: Subscription | undefined;
  resultSub: Subscription | undefined;

  allDataModel: AllDataModel | undefined;

  countryDelegationEmailModel: CountryDelegationEmail | undefined;

  constructor(private route: ActivatedRoute,
    private router: Router,
    public dialog: MatDialog,
    private service: CountryDelegationEmailService) { }

  ngAfterViewInit() {
    setTimeout(() => {
      this.service.stepCriteriaChanged("3");
    });
  }

  ngOnInit(): void {
    this.sub = this.route.parent!.data.subscribe(data => {
      this.allDataModel = data['resolvedData'].allDataModel;

      if (this.allDataModel?.templateConfig?.Id == undefined) {
        this.router.navigate(['/owners/'])
      }
    });
  }

  openTextPopUp(template: EmailTemplate) {
    this.dialog.open(TextResultCountryDelegationEmailWizardComponent, {
      data: template
    });
  }

  onClickBack() {
    if (this.allDataModel?.templateConfig?.Id != undefined)
      this.router.navigate(['owners',this.allDataModel!.templateConfig?.ownerCountrySource,'countryDelegationEmailWizard',this.allDataModel!.searchCountryDelegationEmail!.id,this.allDataModel!.templateConfig?.Id,'manage']);
    else
      this.router.navigate(['owners',this.allDataModel!.searchCountryDelegationEmail!.owner,'countryDelegations',this.allDataModel!.searchCountryDelegationEmail!.id]);
  }

  onClickFinish() {
    this.router.navigate(['owners',this.allDataModel!.searchCountryDelegationEmail!.owner,'countryDelegations',this.allDataModel!.searchCountryDelegationEmail!.id]);
  }

  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
  }
}

Necesito testear el método onClickBack y onClickFinish

Tengo esto:




import { ComponentFixture, TestBed, fakeAsync } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { ResultCountryDelegationEmailWizardComponent } from './result-countryDelegationEmail-wizard.component';
import { MAT_DIALOG_DATA, MatDialogModule, MatDialogRef } from '@angular/material/dialog';
import { NO_ERRORS_SCHEMA } from '@angular/core';

describe('ResultCountryDelegationEmailWizardComponent', () => {
  let component: ResultCountryDelegationEmailWizardComponent;
  let fixture: ComponentFixture<ResultCountryDelegationEmailWizardComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [ ResultCountryDelegationEmailWizardComponent ],
      schemas:[NO_ERRORS_SCHEMA],
      imports:[MatDialogModule],
      providers: [ 
        DatePipe,     
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => 'mockMarketplaceId' }),
            parent: {
                  data: of({ resolvedData: { allDataModel:{templateConfig:{}}} })
            }
          }
        },
        {
          provide: MatDialogRef,
          useValue:{open:()=>{}}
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
        {
          provide: MAT_DIALOG_DATA,
          useValue:{}
        },
        provideHttpClient(withInterceptorsFromDi()),
        provideHttpClientTesting(),       
      ]
    })
    .compileComponents();

    fixture = TestBed.createComponent(ResultCountryDelegationEmailWizardComponent);
    component = fixture.componentInstance;

    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });  
});
