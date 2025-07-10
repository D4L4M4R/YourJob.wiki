Tengo esto:




import { ComponentFixture, TestBed } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { ManageSpecialOffersWizardComponent } from './manage-special-offers-wizard.component';
import { FormArray, FormBuilder, FormsModule, ReactiveFormsModule, Validators } from '@angular/forms';
import { SpecialOffersWizardService } from '../special-offers-wizard.service';
import { AllDataModel, OffersCreateFields, OffersTextsCreateFields } from '../special-offers-wizard';

fdescribe('ManageSpecialOffersWizardComponent', () => {
  let component: ManageSpecialOffersWizardComponent;
  let fixture: ComponentFixture<ManageSpecialOffersWizardComponent>;
  let mockService = jasmine.createSpyObj(['emptyOffer', 'emptyText', 'saveUpdateCriteriaChanged']);
  let fb: FormBuilder = new FormBuilder();

  beforeEach(async () => {
    mockService.saveUpdate$ = of({});
    let offersTextsCreateFields = new OffersTextsCreateFields();
    offersTextsCreateFields.culture = '';
    offersTextsCreateFields.disclaimer = '';
    offersTextsCreateFields.label = '';
    let offersCreateFields: OffersCreateFields = {
      amount: '1000',
      financeMode: 'Cash',
      type: 'Cash',
      minPrice: '500',
      maxPrice: '1500',
      fuelTypes: '',
      make: 'Ford',
      model: 'Focus',
      location: 'Madrid',
      offersTextFields: [{
        culture: 'es', label: 'Label', disclaimer: 'Disclaimer',
        cultureError: undefined,
        labelError: undefined,
        disclaimerError: undefined,
        offerId: undefined,
        index: undefined
      }],
      campaignId: "123",
      index: "1"
    };
    mockService.emptyText.and.returnValue({ offersTextsCreateFields });
    mockService.emptyOffer.and.returnValue({ offersCreateFields });

    await TestBed.configureTestingModule({
      declarations: [ManageSpecialOffersWizardComponent],
      imports: [FormsModule, ReactiveFormsModule],
      providers: [
        DatePipe,
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => 'mockMarketplaceId' }),
            parent: {
              data: of({ resolvedData: { allDataModel: { offersCreateViewModel: { error: null } }, error: null } })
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

    fixture = TestBed.createComponent(ManageSpecialOffersWizardComponent);
    component = fixture.componentInstance;

    component.allDataModel = new AllDataModel();
    component.allDataModel.offersCreateViewModel = {
      specialOfferCode: undefined,
      externalId: undefined,
      partner: undefined,
      country: undefined,
      channel: undefined,
      startDate: undefined,
      endDate: undefined,
      specialOffersFields: [offersCreateFields],
      error: undefined
    };

    component.manageForm = fb.group(
      {
        startDate: ['', [Validators.required]],
        endDate: ['', [Validators.required]],
        specialOffersFields: fb.array([component.buildOffer(offersCreateFields)])
      }
    )

    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should build OffersTextFields from list', () => {
    const text = new OffersTextsCreateFields();
    text.culture = 'es';
    text.label = 'label';
    text.disclaimer = 'disc';
    const result = component.buildOffersTextFieldsFromList([text]);
    expect(result.length).toBe(1);
  });

  it('should add a new offer and update chips', () => {
    const initialLength = component.OffersArray.length;
    component.addOffer();
    expect(component.OffersArray.length).toBe(initialLength + 1);
    expect(component.chips.offerChips.length).toBeGreaterThan(0);
  });

  it('should return text form group controls for an offer', () => {
    const controls = component.getTextsFormGroupControls(0);
    expect(Array.isArray(controls)).toBeTrue();
  });

  it('should submit and call saveUpdateCriteriaChanged', () => {
    component.allDataModel!.offersCreateViewModel!.specialOffersFields = [];
    component.onSubmit();
    expect(component.allDataModel!.createOrReplaceCampaignModel).toBeTruthy();
  });

  it('should convert form to allDataModel correctly', () => {
    component.CopyFormToAllDataModel();
    expect(component.allDataModel!.offersCreateViewModel!.specialOffersFields.length).toBeGreaterThan(0);
  });

  it('should convert to CreateOrReplaceCampaignModel', () => {
    component.allDataModel!.offersCreateViewModel!.channel = 'web';
    component.allDataModel!.offersCreateViewModel!.country = 'ES';
    component.allDataModel!.offersCreateViewModel!.externalId = 'ext123';
    component.allDataModel!.offersCreateViewModel!.partner = 'partner1';
    component.allDataModel!.offersCreateViewModel!.specialOfferCode = 'codeX';

    component.manageForm.patchValue({
      startDate: '2025-01-01',
      endDate: '2025-01-31'
    });

    const model = component.ConvertToCreateOrReplaceCampaignModel();
    expect(model).toBeTruthy();
    expect(model.specialOfferCode).toBeDefined();
  });

  it('should map offers from form', () => {
    const result = component.MapOffers();
    expect(Array.isArray(result)).toBeTrue();
  });

  it('should fill chips from offersCreateViewModel', () => {
    const field = new OffersCreateFields();
    field.fuelTypes = 'diesel';
    field.model = 'model1';
    field.location = 'Madrid';
    component.allDataModel!.offersCreateViewModel!.specialOffersFields = [field];

    component.fillChips();

    expect(component.chips.offerChips.length).toBe(1);
    expect(component.chips.offerChips[0].fuels).toContain('diesel');
    expect(component.chips.offerChips[0].models).toContain('model1');
    expect(component.chips.offerChips[0].locations).toContain('Madrid');
  });

  it('should handle onActionOnOffer correctly (add model)', () => {
    const mockEvent = {
      chipInput: { inputElement: document.createElement('input') },
      value: 'BMW'
    };
    component.onActionOnOffer({ type: 'model', action: 'add', chipEvent: mockEvent, index: 0 });
    expect(component.chips.offerChips[0].models).toContain('BMW');
  });

  it('should handle onActionOnOffer correctly (remove model)', () => {
    component.chips.offerChips.push({ models: ['Audi'], fuels: [], locations: [] });
    component.onActionOnOffer({ type: 'model', action: 'remove', value: 'Audi', index: 0 });
    expect(component.chips.offerChips[0].models).not.toContain('Audi');
  });

  it('should handle onActionOnOffer for adding text', () => {
    spyOn<any>(component, 'addText');
    component.onActionOnOffer({ type: 'text', action: 'add', index: 0 });
    expect((component as any).addText).toHaveBeenCalledWith(0);
  });

});


Pero me da estos errores:

[ManageSpecialOffersWizardComponent](http://localhost:9876/context.html?spec=ManageSpecialOffersWizardComponent) > [should return text form group controls for an offer](http://localhost:9876/context.html?spec=ManageSpecialOffersWizardComponent%20should%20return%20text%20form%20group%20controls%20for%20an%20offer)
TypeError: Cannot read properties of undefined (reading 'get')
    at ManageSpecialOffersWizardComponent.getTextsFormGroupControls (http://localhost:9876/_karma_webpack_/webpack:/src/app/special-offers-wizard/3-manage-special-offers-wizard/manage-special-offers-wizard.component.ts:159:52)
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/special-offers-wizard/3-manage-special-offers-wizard/manage-special-offers-wizard.component.spec.ts:137:32)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:368:34)
    at ZoneImpl.run (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:111:43)
    at runInTestZone (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:216:38)
    at UserContext.<anonymous> (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:234:32)
    at <Jasmine>
[ManageSpecialOffersWizardComponent](http://localhost:9876/context.html?spec=ManageSpecialOffersWizardComponent) > [should convert form to allDataModel correctly](http://localhost:9876/context.html?spec=ManageSpecialOffersWizardComponent%20should%20convert%20form%20to%20allDataModel%20correctly)
Expected 0 to be greater than 0.
    at <Jasmine>
    at UserContext.apply (http://localhost:9876/_karma_webpack_/webpack:/src/app/special-offers-wizard/3-manage-special-offers-wizard/manage-special-offers-wizard.component.spec.ts:149:87)
    at _ZoneDelegate.invoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone.js:369:28)
    at ProxyZoneSpec.onInvoke (http://localhost:9876/_karma_webpack_/webpack:/node_modules/zone.js/fesm2015/zone-testing.js:2081:39)


Me puedes ayudar a corregirlo?