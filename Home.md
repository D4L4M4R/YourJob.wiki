Ahora de aquí:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { Subscription } from 'rxjs';
import { AllDataModel, CreateOrReplaceCampaignModel, OfferModel, OfferModelApi } from '../special-offers-wizard';
import { TextPopUpresultSpecialOffersWizardComponent } from './textPopUp-result-special-offers-wizard.component';
import { MatDialog } from '@angular/material/dialog';
import { SpecialOffersWizardService } from '../special-offers-wizard.service';

@Component({
  selector: 'pm-special-offers-wizard',
  templateUrl: './result-special-offers-wizard.component.html',
})
export class ResultSpecialOffersWizardComponent implements OnInit, OnDestroy {

  sub: Subscription | undefined;
  resultSub: Subscription | undefined;

  allDataModel: AllDataModel | undefined;

  createOrReplaceCampaignModel: CreateOrReplaceCampaignModel | undefined;

  constructor(private route: ActivatedRoute,
    private router: Router,
    public dialog: MatDialog,
    private specialOffersWizardService: SpecialOffersWizardService) { }

  ngAfterViewInit() {
    setTimeout(() => {
      this.specialOffersWizardService.stepCriteriaChanged("4");
    });
  }

  ngOnInit(): void {
    this.sub = this.route.parent!.data.subscribe(data => {
      this.allDataModel = data['resolvedData'].allDataModel;

      if (this.allDataModel?.offersCreateViewModel?.specialOfferCode == undefined) {
        this.router.navigate(['/specialOffersWizard/'])
      }
    });
  }

  openTextPopUp(offer: OfferModelApi) {
    this.dialog.open(TextPopUpresultSpecialOffersWizardComponent, {
      data: offer
    });
  }

  onClickBack() {
    if (this.allDataModel?.offersCreateEmptyOffersVM?.externalId == undefined)
      this.router.navigate(['/specialOffersWizard/manage/'])
    else
      this.router.navigate(['/specialOffersWizard/create/']);
  }

  onClickFinish() {
    //TODO redirect to search main page
    this.router.navigate(['/specialOffersWizard'])
  }

  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
  }
}

Necesito tests para cubrir los métodos openTextPopUp y onClickBack

Tengo esto:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { ResultSpecialOffersWizardComponent } from './result-special-offers-wizard.component';

describe('ResultSpecialOffersWizardComponent', () => {
  let component: ResultSpecialOffersWizardComponent;
  let fixture: ComponentFixture<ResultSpecialOffersWizardComponent>;
  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [ ResultSpecialOffersWizardComponent ],
      providers: [ 
        DatePipe,     
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => 'mockMarketplaceId' }),
            parent: {
                  data: of({ resolvedData: { allDataModel: {}, error: null } })
            }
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

    fixture = TestBed.createComponent(ResultSpecialOffersWizardComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });  
});
