Ahora de este componente sólo los switch del método SetStep:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { MatDialog } from '@angular/material/dialog';
import { ActivatedRoute, Router } from '@angular/router';
import { Subscription } from 'rxjs';
import { ConfirmDialogComponent } from '../shared/confirm-dialog/confirm-dialog.component';
import { AllDataModel } from './special-offers-wizard';
import { SpecialOffersWizardService } from './special-offers-wizard.service';
import { ComponentBase } from '../core/componentBase';

@Component({
  selector: 'pm-special-offers-wizard',
  templateUrl: './special-offers-wizard.component.html',
})
export class SpecialOffersWizardComponent extends ComponentBase implements OnInit, OnDestroy {

  step1: string = "disabled";
  step2: string = "disabled";
  step3: string = "disabled";
  step4: string = "disabled";
  sub: Subscription | undefined;
  stepsSub: Subscription | undefined;
  allDataModel: AllDataModel | undefined;

  constructor(private route: ActivatedRoute,
    dialog: MatDialog,
    private router: Router,
    private specialOffersWizardService: SpecialOffersWizardService) { 
      super(dialog);
    }

  ngOnInit(): void {
    this.sub = this.route.data.subscribe(data => {
      let dataAux =  data['resolvedData'];
      if(dataAux.error)
      {
        this.openDialog(dataAux.error);
      }
      else
      {
        this.allDataModel = dataAux.allDataModel;
      }

    });

    this.SetStep(1);

    this.stepsSub = this.specialOffersWizardService.step$.subscribe(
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
        this.specialOffersWizardService.emptyAllDataModel(this.allDataModel);
        this.router.navigate(['/specialOffersWizard/'])
      }
    });
  }

  SetStep(page: number) {

    switch (page) {
      case 1:
        this.step1 = "active";
        this.step2 = "finish";
        this.step3 = "finish";
        this.step4 = "finish";
        break;
      case 2:
        this.step1 = "finish";
        this.step2 = "active";
        this.step3 = "finish";
        this.step4 = "finish";
        break;
      case 3:
        this.step1 = "finish";
        this.step2 = "finish";
        this.step3 = "active";
        this.step4 = "finish";
        break;
      case 4:
        this.step1 = "finish";
        this.step2 = "finish";
        this.step3 = "finish";
        this.step4 = "active";
        break;
      default:
        this.step1 = "disabled";
        this.step2 = "disabled";
        this.step3 = "disabled";
        this.step4 = "disabled";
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

Tengo esto:




import { ComponentFixture, TestBed, fakeAsync } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { SpecialOffersWizardComponent } from './special-offers-wizard.component';

describe('SpecialOffersWizardComponent', () => {
  let component: SpecialOffersWizardComponent;
  let fixture: ComponentFixture<SpecialOffersWizardComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [ SpecialOffersWizardComponent ],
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

    fixture = TestBed.createComponent(SpecialOffersWizardComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });  
});
