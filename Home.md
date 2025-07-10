Ahora este:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { Subscription } from 'rxjs';
import { AdvantageCodeModel, AllDataModel, OfferModel, OfferTextsModel, OffersCreateEmptyOffersVM, OffersCreateFields, OffersCreateViewModel, OffersTextsCreateFields, SpecialOffersSearchVM } from '../special-offers-wizard';
import SpecialOffersWizardHelper from '../special-offers-wizard-helper';
import { SpecialOffersWizardService } from '../special-offers-wizard.service';
import { ComponentBase } from 'src/app/core/componentBase';
import { MatDialog } from '@angular/material/dialog';

@Component({
  selector: 'pm-special-offers-wizard',
  templateUrl: './search-special-offers-wizard.component.html',
})

export class SearchSpecialOffersWizardComponent extends ComponentBase implements OnInit, OnDestroy {
  invalidOwner = false;
  sub: Subscription | undefined;
  searchSub!: Subscription | undefined;

  allDataModel: AllDataModel | undefined;

  constructor(private route: ActivatedRoute,
    private router: Router,
    private specialOffersWizardService: SpecialOffersWizardService, dialog: MatDialog) {
      super(dialog);
  }

  ngAfterViewInit() {
    setTimeout(() => {
      this.specialOffersWizardService.stepCriteriaChanged("1");
    });
  }

  ngOnInit(): void {
    this.sub = this.route.parent!.data.subscribe(data => {
      this.allDataModel = data['resolvedData'].allDataModel;      
    });

    this.route.queryParams.subscribe(data => {
      let code = data["specialOfferCode"];

      if (code != undefined) {
        let externalId = data["externalId"];
        let partner = data["partner"];
        let country = data["country"];
        let channel = data["channel"];

        let specialOffersSearchVM = new SpecialOffersSearchVM(code, externalId, partner, country, channel);
        this.allDataModel!.specialOffersSearchVM = specialOffersSearchVM;
        this.PerformSearch();
      }
    });

    this.searchSub = this.specialOffersWizardService.search$.subscribe(
      {
        next: (result) => {

          let goToManage:boolean = false;
          goToManage = this.manageResult(result);

          this.navigateToNextScreen(goToManage);
        },
        error: (error) => 
        {
            this.openDialog(error.friendlyMessage);
            //this.router.navigate(['/specialOffersWizard'])
        }
      });
  }
  
  manageResult(result: AdvantageCodeModel):boolean {
    if (result == null) {

      let offersCreateEmptyOffersVM = new OffersCreateEmptyOffersVM();
      offersCreateEmptyOffersVM.specialOfferCode = this.allDataModel?.specialOffersSearchVM.code;
      offersCreateEmptyOffersVM.externalId = this.allDataModel?.specialOffersSearchVM.externalId;
      offersCreateEmptyOffersVM.partner = this.allDataModel?.specialOffersSearchVM.partner;
      offersCreateEmptyOffersVM.country = this.allDataModel?.specialOffersSearchVM.locale;
      offersCreateEmptyOffersVM.channel = this.allDataModel?.specialOffersSearchVM.channel;

      //offersCreateViewModel stored here if it's empty
      this.allDataModel!.offersCreateEmptyOffersVM = offersCreateEmptyOffersVM;

      //delete previous data
      let offersCreateViewModel = new OffersCreateViewModel();
      //offersCreateViewModel stored here if it's empty
      this.allDataModel!.offersCreateViewModel = offersCreateViewModel;
      return false;
    }
    else {
      let offersCreateViewModel = new OffersCreateViewModel();
      offersCreateViewModel.partner = SpecialOffersWizardHelper.SplitTenant(result.tenant, 0);
      offersCreateViewModel.country = SpecialOffersWizardHelper.SplitTenant(result.tenant, 1);
      offersCreateViewModel.channel = SpecialOffersWizardHelper.SplitTenant(result.tenant, 2);
      offersCreateViewModel.startDate = result.startDate;
      offersCreateViewModel.endDate = result.endDate;
      offersCreateViewModel.specialOffersFields = SpecialOffersWizardHelper.MapOffers(result.offers!);
      offersCreateViewModel.externalId = result.externalId;
      offersCreateViewModel.specialOfferCode = result.specialOfferCode;
      
      //offersCreateViewModel stored here if it's NOT empty
      this.allDataModel!.offersCreateViewModel = offersCreateViewModel;
      return true;
    }
  }

  onNewCriteria(data: any) {
    this.allDataModel!.specialOffersSearchVM.locale = data.ownerId;
    this.invalidOwner = false;
  }

  navigateToNextScreen(goToManage:boolean) {
    if (goToManage)
      this.router.navigate(['/specialOffersWizard/manage'])
    else
      this.router.navigate(['/specialOffersWizard/create'])
  }

  PerformSearch() {
    if (this.allDataModel!.specialOffersSearchVM.locale == "")
      this.invalidOwner = true;
    else
      this.specialOffersWizardService.searchCriteriaChanged(this.allDataModel!.specialOffersSearchVM);
  }

  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.searchSub)
      this.searchSub.unsubscribe();
  }
}

function MapOffers(receivedOffers: OfferModel[]): OffersCreateFields[] {
  let mappedOffersList: OffersCreateFields[] = [];

  receivedOffers!.forEach(element => {
    let offer = new OffersCreateFields();
    offer.amount = element.amount?.toString();
    offer.financeMode = element.offerConditions?.financeMode;
    offer.fuelTypes = element.offerConditions?.fuelTypes?.toString();
    offer.location = element.offerConditions?.location?.toString();
    offer.make = element.offerConditions?.make;
    offer.maxPrice = element.maxPrice?.toString();
    offer.minPrice = element.minPrice?.toString();
    offer.model = element.offerConditions?.model?.toString();
    offer.offersTextFields = MapTexts(element.offerTexts);
    offer.type = element.type;

    mappedOffersList.push(offer);
  });

  return mappedOffersList;
}

function MapTexts(receivedOfferTexts: OfferTextsModel[]): OffersTextsCreateFields[] {
  let mappedTextsList: OffersTextsCreateFields[] = [];

  receivedOfferTexts.forEach(element => {
    let text = new OffersTextsCreateFields();
    text.culture = element.culture;
    text.disclaimer = element.disclaimer;
    text.label = element.label;

    mappedTextsList.push(text);
  });

  return mappedTextsList;
}

Del que necesito tests para cubrir MapTexts, MapOffers, PerformSearch, onNewCriteria y de manageResult cuando result!=null

Esto es lo que tengo:




import { ComponentFixture, TestBed, fakeAsync } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { SearchSpecialOffersWizardComponent } from './search-special-offers-wizard.component';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
import { SpecialOffersWizardService } from '../special-offers-wizard.service';

describe('SearchSpecialOffersWizardComponent', () => {
  let component: SearchSpecialOffersWizardComponent;
  let fixture: ComponentFixture<SearchSpecialOffersWizardComponent>;

  beforeEach(async () => {
    let mockService = jasmine.createSpyObj(['CallToSearch']);  
    mockService.search$ = of(null);

    await TestBed.configureTestingModule({
      declarations: [ SearchSpecialOffersWizardComponent ],
      imports:[FormsModule, ReactiveFormsModule],
      providers: [ 
        DatePipe,     
        {
          provide: ActivatedRoute,
          useValue: {
            queryParams: of({ }),
            parent: {
                  data: of({ resolvedData: { allDataModel: {specialOffersSearchVM: {code:'',externalId:'',partner:'',locale:'',channel:''}}}, error: null } )
            }
          }
        },
        {
            provide: SpecialOffersWizardService, useValue: mockService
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

    fixture = TestBed.createComponent(SearchSpecialOffersWizardComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });  
});
