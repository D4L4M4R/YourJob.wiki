De aquí:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { Subscription } from 'rxjs';
import { AdvantageCodeModel, AllDataModel, OffersCreateEmptyOffersVM, OffersCreateViewModel, SpecialOffersSearchVM } from '../special-offers-wizard';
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

Tengo esto:

import { ComponentFixture, TestBed } from '@angular/core/testing';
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
import { AdvantageCodeModel } from '../special-offers-wizard';

describe('SearchSpecialOffersWizardComponent', () => {
  let component: SearchSpecialOffersWizardComponent;
  let fixture: ComponentFixture<SearchSpecialOffersWizardComponent>;
  let mockService: jasmine.SpyObj<SpecialOffersWizardService>;

  beforeEach(async () => {
    mockService = jasmine.createSpyObj('SpecialOffersWizardService', ['stepCriteriaChanged', 'searchCriteriaChanged']);
    mockService.search$ = of({} as AdvantageCodeModel);

    await TestBed.configureTestingModule({
      declarations: [SearchSpecialOffersWizardComponent],
      imports: [FormsModule, ReactiveFormsModule],
      providers: [
        DatePipe,
        {
          provide: ActivatedRoute,
          useValue: {
            queryParams: of({}),
            parent: {
              data: of({ resolvedData: { allDataModel: { specialOffersSearchVM: { code: '', externalId: '', partner: '', locale: '', channel: '' } } }, error: null })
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

  describe('PerformSearch', () => {
    it('should set invalidOwner to true if locale is empty', () => {
      component.allDataModel!.specialOffersSearchVM.locale = '';
      component.PerformSearch();
      expect(component.invalidOwner).toBeTrue();
      expect(mockService.searchCriteriaChanged).not.toHaveBeenCalled();
    });

    it('should call searchCriteriaChanged if locale is not empty', () => {
      const vm = component.allDataModel!.specialOffersSearchVM;
      vm.locale = 'ES';
      component.PerformSearch();
      expect(component.invalidOwner).toBeFalse();
      expect(mockService.searchCriteriaChanged).toHaveBeenCalledWith(vm);
    });
  });

  describe('onNewCriteria', () => {
    it('should update locale and reset invalidOwner', () => {
      component.allDataModel!.specialOffersSearchVM.locale = '';
      component.invalidOwner = true;

      component.onNewCriteria({ ownerId: 'FR' });

      expect(component.allDataModel!.specialOffersSearchVM.locale).toBe('FR');
      expect(component.invalidOwner).toBeFalse();
    });
  });

  describe('manageResult', () => {
    it('should return true and fill offersCreateViewModel when result is not null', () => {
      const mockResult: AdvantageCodeModel = {
        tenant: 'ALD-ES-carmarketB2C',
        startDate: '2023-01-01',
        endDate: '2023-12-31',
        externalId: 'external123',
        specialOfferCode: 'code123',
        offers: [
          {
            amount: 100,
            maxPrice: 200,
            minPrice: 50,
            offerConditions: {
              fuelTypes: ['diesel'],
              financeMode: 'Lease',
              location: ['Madrid'],
              make: 'Ford',
              model: ['Focus']
            },
            offerTexts: [
              { culture: 'es', disclaimer: 'desc', label: 'label' }
            ],
            type: 'Standard'
          }
        ],
        offersCount: undefined,
        index: undefined
      };

      const result = component.manageResult(mockResult);
      expect(result).toBeTrue();
      expect(component.allDataModel!.offersCreateViewModel).toBeDefined();
      expect(component.allDataModel!.offersCreateViewModel?.partner).toBe('ALD');
    });
  });
});

Y me falta por cubrir el método manageResult