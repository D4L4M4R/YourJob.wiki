import { ComponentFixture, TestBed } from '@angular/core/testing';
import { ActivatedRoute, Router } from '@angular/router';
import { of } from 'rxjs';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { SearchSpecialOffersWizardComponent } from './search-special-offers-wizard.component';
import { SpecialOffersWizardService } from '../special-offers-wizard.service';
import { AllDataModel, SpecialOffersSearchVM, AdvantageCodeModel, OfferModel, OfferTextsModel } from '../special-offers-wizard';

describe('SearchSpecialOffersWizardComponent', () => {
  let component: SearchSpecialOffersWizardComponent;
  let fixture: ComponentFixture<SearchSpecialOffersWizardComponent>;
  let mockRouter = { navigate: jasmine.createSpy('navigate') };
  let mockService: jasmine.SpyObj<SpecialOffersWizardService>;

  beforeEach(async () => {
    mockService = jasmine.createSpyObj('SpecialOffersWizardService', ['stepCriteriaChanged', 'searchCriteriaChanged']);
    mockService.search$ = of(null);

    await TestBed.configureTestingModule({
      declarations: [SearchSpecialOffersWizardComponent],
      imports: [FormsModule, ReactiveFormsModule],
      providers: [
        { provide: ActivatedRoute, useValue: {
            queryParams: of({}),
            parent: { data: of({
              resolvedData: {
                allDataModel: {
                  specialOffersSearchVM: {
                    code: '',
                    externalId: '',
                    partner: '',
                    locale: '',
                    channel: ''
                  }
                }
              }
            })}
        }},
        { provide: Router, useValue: mockRouter },
        { provide: SpecialOffersWizardService, useValue: mockService },
        { provide: MatDialog, useValue: {} }
      ]
    }).compileComponents();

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
        ]
      };

      const result = component.manageResult(mockResult);
      expect(result).toBeTrue();
      expect(component.allDataModel!.offersCreateViewModel).toBeDefined();
      expect(component.allDataModel!.offersCreateViewModel.partner).toBe('ALD');
    });
  });
});
