De aquí:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { MatDialog } from '@angular/material/dialog';
import { ActivatedRoute, Router } from '@angular/router';
import { Subscription } from 'rxjs';
import { ConfirmDialogComponent } from 'src/app/shared/confirm-dialog/confirm-dialog.component';
import { AllDataModel } from '../countryDelegationEmail';
import { CountryDelegationEmailService } from '../countryDelegationEmail.service';

@Component({
  selector: 'pm-country-delegation-email-wizard',
  templateUrl: './countryDelegationEmail-wizard.component.html',
})
export class CountryDelegationEmailWizardComponent implements OnInit, OnDestroy {

  step1: string = "disabled";
  step2: string = "disabled";
  step3: string = "disabled";
  sub: Subscription | undefined;
  stepsSub: Subscription | undefined;
  allDataModel: AllDataModel | undefined;

  constructor(private route: ActivatedRoute,
    public dialog: MatDialog,
    private router: Router,
    private countryDelegationEmailWizardService: CountryDelegationEmailService) { }

  ngOnInit(): void {
    this.sub = this.route.data.subscribe(data => {
      this.allDataModel = data['resolvedData'].allDataModel;
    });

    this.SetStep(1);

    this.stepsSub = this.countryDelegationEmailWizardService.step$.subscribe(
      {
        next: (step) => {
          this.SetStep(+step);
        },
        error: (error) => console.log(error)
      });

  }

  onClickStart() {
    const dialogRef = this.dialog.open(ConfirmDialogComponent, {
      width: '250px',
      data: { title: 'Confirm', message: "If you continue, all form data will be reset" }
    });

    dialogRef.afterClosed().subscribe(result => {
      if (result === true) {
        this.router.navigate(['/countryDelegationEmailWizard/',this.allDataModel!.templateConfig!.ownerCountrySource,this.allDataModel!.templateConfig!.countryDelegationEmailId,this.allDataModel!.templateConfig!.Id])
      }
    });
  }

  SetStep(page: number) {

    switch (page) {
      case 1:
        this.step1 = "active";
        this.step2 = "finish";
        this.step3 = "finish";
        break;
      case 2:
        this.step1 = "finish";
        this.step2 = "active";
        this.step3 = "finish";
        break;
      case 3:
        this.step1 = "finish";
        this.step2 = "finish";
        this.step3 = "active";
        break;
      default:
        this.step1 = "disabled";
        this.step2 = "disabled";
        this.step3 = "disabled";
        break;
    }
  }

  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.stepsSub)
      this.stepsSub.unsubscribe();
  }
}

Necesito tests para onClickStart y SetStep en los casos 2,3 y default

Tengo esto:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { CountryDelegationEmailWizardComponent } from './countryDelegationEmail-wizard.component';

describe('CountryDelegationEmailWizardComponent', () => {
  let component: CountryDelegationEmailWizardComponent;
  let fixture: ComponentFixture<CountryDelegationEmailWizardComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [ CountryDelegationEmailWizardComponent ],
      providers: [ 
        DatePipe,     
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => 'mockMarketplaceId' }),
                  data: of({ resolvedData: { campaignDetail: {}, error: null } })
          }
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

    fixture = TestBed.createComponent(CountryDelegationEmailWizardComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });  
});
