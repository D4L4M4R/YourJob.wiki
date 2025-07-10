De este:

import { Component, ElementRef, OnDestroy, OnInit, ViewChild } from '@angular/core';
import { MatDialog } from '@angular/material/dialog';
import { ActivatedRoute, Router } from '@angular/router';
import { Subscription } from 'rxjs';
import { SimpleDialogComponent } from 'src/app/shared/simple-dialog/simple-dialog.component';
import { AllDataModel, OffersCreateFields, OffersCreateViewModel, OffersTextsCreateFields } from '../special-offers-wizard';
import { SpecialOffersWizardService } from '../special-offers-wizard.service';

declare function LeaseOffersChangeJS(): any;
declare function LoanOffersChangeJS(): any;
declare function CashOffersChangeJS(): any;
declare function startJS(): any;

@Component({
  selector: 'pm-special-offers-wizard',
  templateUrl: './create-special-offers-wizard.component.html',
})
export class CreateSpecialOffersWizardComponent implements OnInit, OnDestroy {
  @ViewChild('LeaseOfferRanges') LeaseOfferRangesInput!: ElementRef;
  @ViewChild('LoanOfferRanges') LoanOfferRangesInput!: ElementRef;
  @ViewChild('CashOfferRanges') CashOfferRangesInput!: ElementRef;

  sub: Subscription | undefined;

  allDataModel: AllDataModel | undefined;

  constructor(private route: ActivatedRoute,
    private router: Router,
    private specialOffersWizardService: SpecialOffersWizardService,
    public dialog: MatDialog) { }

  ngAfterViewInit() {
    setTimeout(() => {
      this.specialOffersWizardService.stepCriteriaChanged("2");
    });
  }

  ngOnInit(): void {
    this.sub = this.route.parent!.data.subscribe(data => {
      this.allDataModel = data['resolvedData'].allDataModel;

      startJS();

      if (this.allDataModel?.offersCreateEmptyOffersVM?.specialOfferCode == undefined) {
        this.router.navigate(['/specialOffersWizard/'])
      }
    });
  }

  onClickBack() {
    this.specialOffersWizardService.resetAllDataModel(this.allDataModel);
    this.router.navigate(['/specialOffersWizard/search'],
      {
        queryParams: { ownerId: this.allDataModel!.specialOffersSearchVM.locale }
      });
  }

  onClickCreate() {

    if (this.allDataModel!.offersCreateEmptyOffersVM!.leaseOffers == undefined && this.allDataModel!.offersCreateEmptyOffersVM!.cashOffers == undefined && this.allDataModel!.offersCreateEmptyOffersVM!.loanOffers == undefined) {
      this.dialog.open(SimpleDialogComponent, {
        data: "You must include 1 finance mode offer at least"
      });
    }
    else {

      this.allDataModel!.offersCreateEmptyOffersVM!.cashOfferRanges = this.CashOfferRangesInput.nativeElement.value
      this.allDataModel!.offersCreateEmptyOffersVM!.leaseOfferRanges = this.LeaseOfferRangesInput.nativeElement.value;
      this.allDataModel!.offersCreateEmptyOffersVM!.loanOfferRanges = this.LoanOfferRangesInput.nativeElement.value

      this.allDataModel!.offersCreateEmptyOffersVM!.specialOfferCode = this.allDataModel!.specialOffersSearchVM.code;
      this.allDataModel!.offersCreateEmptyOffersVM!.externalId = this.allDataModel!.specialOffersSearchVM.externalId;
      this.allDataModel!.offersCreateEmptyOffersVM!.partner = this.allDataModel!.specialOffersSearchVM.partner;
      this.allDataModel!.offersCreateEmptyOffersVM!.country = this.allDataModel!.specialOffersSearchVM.locale;
      this.allDataModel!.offersCreateEmptyOffersVM!.channel = this.allDataModel!.specialOffersSearchVM.channel;

      this.allDataModel!.offersCreateViewModel = this.GetCreateViewModel();

      this.router.navigate(['/specialOffersWizard/manage']);
    }
  }

  GetCreateViewModel(): OffersCreateViewModel {
    let offersCreateEmptyOffersVM = this.allDataModel!.offersCreateEmptyOffersVM!
    let offersCreateVM: OffersCreateViewModel;
    offersCreateVM = offersCreateEmptyOffersVM;

    if (offersCreateEmptyOffersVM.leaseOffers! > 0 && offersCreateEmptyOffersVM.leaseOfferRanges != undefined && offersCreateEmptyOffersVM.leaseOfferRanges != "") {
      var ranges = offersCreateEmptyOffersVM.leaseOfferRanges.split(',');
      for (var i = 0; i < offersCreateEmptyOffersVM.leaseOffers!; i++) {
        let minValue = +ranges[i * 2];
        var maxValue = 999999999999999;
        if (i < offersCreateEmptyOffersVM.leaseOffers! - 1) {
          maxValue = +ranges[(i * 2) + 1];
        }
        let item = new OffersCreateFields();

        item.financeMode = "Lease";
        item.minPrice = minValue == 0 ? "" : minValue.toString();
        item.maxPrice = maxValue == 999999999999999 ? "" : maxValue.toString();

        let item2 = new OffersTextsCreateFields();
        item2.culture = offersCreateEmptyOffersVM.globalCulture ?? "";
        item2.label = offersCreateEmptyOffersVM.leaseLabel ?? "";
        item2.disclaimer = offersCreateEmptyOffersVM.leaseDisclaimer ?? "";

        item.offersTextFields.push(item2);

        offersCreateVM.specialOffersFields.push(item);
      }
    }

    if (offersCreateEmptyOffersVM.cashOffers! > 0 && offersCreateEmptyOffersVM.cashOfferRanges != undefined && offersCreateEmptyOffersVM.cashOfferRanges != "") {
      var ranges = offersCreateEmptyOffersVM.cashOfferRanges.split(',');
      for (var i = 0; i < offersCreateEmptyOffersVM.cashOffers!; i++) {
        let minValue = +ranges[i * 2];
        var maxValue = 999999999999999;
        if (i < offersCreateEmptyOffersVM.cashOffers! - 1) {
          maxValue = +ranges[(i * 2) + 1];
        }
        let item = new OffersCreateFields();

        item.financeMode = "Cash";
        item.minPrice = minValue == 0 ? "" : minValue.toString();
        item.maxPrice = maxValue == 999999999999999 ? "" : maxValue.toString();

        let item2 = new OffersTextsCreateFields();
        item2.culture = offersCreateEmptyOffersVM.globalCulture ?? "";
        item2.label = offersCreateEmptyOffersVM.cashLabel ?? "";
        item2.disclaimer = offersCreateEmptyOffersVM.cashDisclaimer ?? "";

        item.offersTextFields.push(item2);

        offersCreateVM.specialOffersFields.push(item);
      }
    }

    if (offersCreateEmptyOffersVM.loanOffers! > 0 && offersCreateEmptyOffersVM.loanOfferRanges != undefined && offersCreateEmptyOffersVM.loanOfferRanges != "") {
      var ranges = offersCreateEmptyOffersVM.loanOfferRanges.split(',');
      for (var i = 0; i < offersCreateEmptyOffersVM.loanOffers!; i++) {
        let minValue = +ranges[i * 2];
        var maxValue = 999999999999999;
        if (i < offersCreateEmptyOffersVM.loanOffers! - 1) {
          maxValue = +ranges[(i * 2) + 1];
        }
        let item = new OffersCreateFields();

        item.financeMode = "Loan";
        item.minPrice = minValue == 0 ? "" : minValue.toString();
        item.maxPrice = maxValue == 999999999999999 ? "" : maxValue.toString();

        let item2 = new OffersTextsCreateFields();
        item2.culture = offersCreateEmptyOffersVM.globalCulture ?? "";
        item2.label = offersCreateEmptyOffersVM.loanLabel ?? "";
        item2.disclaimer = offersCreateEmptyOffersVM.loanDisclaimer ?? "";

        item.offersTextFields.push(item2);

        offersCreateVM.specialOffersFields.push(item);
      }
    }
    return offersCreateVM;
  }

  LeaseOffersChange() {
    LeaseOffersChangeJS();
  }

  LoanOffersChange() {
    LoanOffersChangeJS();
  }

  CashOffersChange() {
    CashOffersChangeJS();
  }

  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
  }
}

Necesito cubrir los métodos onClickCreate (ambas partes del if), GetCreateViewModel (los 3 if)


ya tengo esto:

import { ComponentFixture, TestBed } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { CreateSpecialOffersWizardComponent } from './create-special-offers-wizard.component';

describe('CreateSpecialOffersWizardComponent', () => {
  let component: CreateSpecialOffersWizardComponent;
  let fixture: ComponentFixture<CreateSpecialOffersWizardComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [ CreateSpecialOffersWizardComponent ],
      providers: [ 
        DatePipe,     
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => 'mockMarketplaceId' }),
            parent: {
                  data: of({ resolvedData: { allDataModel: {offersCreateEmptyOffersVM:{}}, error: null } })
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

    fixture = TestBed.createComponent(CreateSpecialOffersWizardComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });  
});
