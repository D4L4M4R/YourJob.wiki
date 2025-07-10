Ahora de aquí:

import { Component, OnDestroy, OnInit } from '@angular/core';
import { FormArray, FormBuilder, FormGroup, Validators } from '@angular/forms';
import { ActivatedRoute, Router } from '@angular/router';
import { Subscription } from 'rxjs';
import { AllDataModel, Chips, CreateOrReplaceCampaignModel, OfferChips, OfferModelApi, OffersCreateEmptyOffersVM, OffersCreateFields, OffersCreateViewModel, OffersTextsCreateFields } from '../special-offers-wizard';
import { SpecialOffersWizardService } from '../special-offers-wizard.service';
import { COMMA, ENTER } from '@angular/cdk/keycodes';
import { MatChipInputEvent } from '@angular/material/chips';
import { FinanceModesSpecialOffers } from 'src/app/enums/enumFinanceModesSpecialOffers';
import { OfferType } from 'src/app/enums/enumOfferType';

@Component({
  selector: 'pm-special-offers-wizard',
  templateUrl: './manage-special-offers-wizard.component.html',
})

export class ManageSpecialOffersWizardComponent implements OnInit, OnDestroy {


  sub: Subscription | undefined;
  saveUpdateSub: Subscription | undefined;

  allDataModel: AllDataModel | undefined;

  manageForm!: FormGroup;

  readonly separatorKeysCodes: number[] = [ENTER, COMMA];

  constructor(private router: Router,
    private route: ActivatedRoute,
    private fb: FormBuilder,
    private specialOffersWizardService: SpecialOffersWizardService) {
  }

  ngAfterViewInit() {
    setTimeout(() => {
      this.specialOffersWizardService.stepCriteriaChanged("3");
    });
  }

  ngOnInit(): void {
    this.sub = this.route.parent!.data.subscribe(data => {
      this.allDataModel = data['resolvedData'].allDataModel;
      this.allDataModel!.offersCreateEmptyOffersVM = undefined
      this.fillChips();

      if (this.allDataModel?.offersCreateViewModel?.specialOfferCode == undefined) {
        this.router.navigate(['/specialOffersWizard/'])
      }
    });

    this.saveUpdateSub = this.specialOffersWizardService.saveUpdate$.subscribe(
      {
        next: () => {
          this.allDataModel!.offersCreateViewModel!.error = undefined;
          this.router.navigate(['/specialOffersWizard/result'])
        },
        error: (error) => {
          this.allDataModel!.offersCreateViewModel!.error = error;
          this.router.navigate(['/specialOffersWizard/result'])
        }
      });

    this.initReactiveForm();
    this.fillForm();
  } 

  initReactiveForm() {
    this.manageForm = this.fb.group(
      {
        startDate: ['', [Validators.required]],
        endDate: ['', [Validators.required]],
        specialOffersFields: this.fb.array([this.buildOffer(this.specialOffersWizardService.emptyOffer())])
      }
    )
  }

  buildOffer(offersCreateFields: OffersCreateFields): FormGroup {
    return this.fb.group({
      type: [offersCreateFields.type, Validators.required],
      amount: [offersCreateFields.amount, [Validators.required,Validators.min(0)]],
      financeMode: [offersCreateFields.financeMode, Validators.required],
      minPrice: [offersCreateFields.minPrice, Validators.min(0)],
      maxPrice: [offersCreateFields.maxPrice,Validators.min(0)],
      fuelTypes: [offersCreateFields.fuelTypes],
      make: [offersCreateFields.make],
      model: [offersCreateFields.model],
      location: [location],
      offersTextFields: this.fb.array([this.buildText(this.specialOffersWizardService.emptyText())])
    });
  }

  buildText(offersTextsCreateFields: OffersTextsCreateFields): FormGroup {
    return this.fb.group({
      culture: [offersTextsCreateFields.culture, [Validators.required, Validators.maxLength(5)]],
      label: [offersTextsCreateFields.label, Validators.required],
      disclaimer: [offersTextsCreateFields.disclaimer, Validators.required]
    });
  }

  fillForm() {
    this.manageForm.reset({
      startDate: this.allDataModel?.offersCreateViewModel?.startDate,
      endDate: this.allDataModel?.offersCreateViewModel?.endDate,
    });
    this.manageForm.setControl('specialOffersFields', this.fb.array(this.buildSpecialOffersFieldsFromList(this.allDataModel?.offersCreateViewModel?.specialOffersFields!)));

  }

  buildSpecialOffersFieldsFromList(OffersFields: OffersCreateFields[]): FormGroup[] {
    let formGroups: FormGroup[] = [];

    if (OffersFields) {
      OffersFields.forEach(offer => {
        let offersCreateFieldsFB = this.buildOffer(offer);
        offersCreateFieldsFB.setControl('offersTextFields', this.fb.array(this.buildOffersTextFieldsFromList(offer.offersTextFields)));
        formGroups.push(offersCreateFieldsFB);
      });
    };

    return formGroups;
  }

  buildOffersTextFieldsFromList(OffersTexts: OffersTextsCreateFields[]): FormGroup[] {
    let formGroups: FormGroup[] = [];

    if (OffersTexts) {
      OffersTexts.forEach(text => {
        formGroups.push(this.buildText(text));
      });
    };

    return formGroups;
  }

  get OffersArray(): FormArray {
    return this.manageForm.get('specialOffersFields') as FormArray;
  }

  addOffer(): void {
    let offer = new OfferChips();
    this.chips!.offerChips.push(offer);

    this.OffersArray.push(this.buildOffer(this.specialOffersWizardService.emptyOffer()));
  }

 

  private textsArray(offerIndex: number): FormArray {
    let specialOffersFieldsFA = this.OffersArray.at(offerIndex) as FormGroup;

    return specialOffersFieldsFA.get('offersTextFields') as FormArray;
  } 

  

  getTextsFormGroupControls(i: number) {
    let specialOffersFieldsFA = this.OffersArray.at(i) as FormArray;
    let offersTextFieldsFA = specialOffersFieldsFA.get('offersTextFields') as FormArray;
    let controls = offersTextFieldsFA.controls;

    return controls;
  }

  onClickBack() {
    this.specialOffersWizardService.resetAllDataModel(this.allDataModel);
    this.router.navigate(['/specialOffersWizard/search'],
      {
        queryParams: { ownerId: this.allDataModel!.specialOffersSearchVM.locale }
      });
  }

  onSubmit() {
    this.allDataModel!.createOrReplaceCampaignModel = this.ConvertToCreateOrReplaceCampaignModel();
    this.CopyFormToAllDataModel();
    this.specialOffersWizardService.saveUpdateCriteriaChanged(this.allDataModel!.createOrReplaceCampaignModel!);
  }
  CopyFormToAllDataModel() {
    let offersCreateViewModel = this.allDataModel!.offersCreateViewModel!;
    offersCreateViewModel.specialOffersFields = [];
    let formValues: OffersCreateFields[] = [];
    formValues = this.manageForm.value['specialOffersFields'];

    formValues.forEach((item, index) => {
      let newOffersCreateFields = new OffersCreateFields();
      newOffersCreateFields.amount = item.amount!;
      newOffersCreateFields.financeMode = item.financeMode!;
      newOffersCreateFields.fuelTypes = this.chips?.offerChips[index].fuels?.toString();
      newOffersCreateFields.location = this.chips?.offerChips[index].locations?.toString();
      newOffersCreateFields.make = item.make!
      newOffersCreateFields.maxPrice = item.maxPrice == undefined || item.maxPrice == null ? "" : item.maxPrice;
      newOffersCreateFields.minPrice = item.minPrice!;
      newOffersCreateFields.model = this.chips?.offerChips[index].models?.toString();
      newOffersCreateFields.type = item.type!;

      item.offersTextFields.forEach((element2, index2) => {
        let newOffersTextsCreateFields = new OffersTextsCreateFields();
        newOffersTextsCreateFields.culture = element2.culture!;
        newOffersTextsCreateFields.disclaimer = element2.disclaimer!
        newOffersTextsCreateFields.label = element2.label!;
        newOffersCreateFields.offersTextFields.push(newOffersTextsCreateFields);
      });

      offersCreateViewModel.specialOffersFields.push(newOffersCreateFields);
    });

    this.allDataModel!.offersCreateViewModel = offersCreateViewModel;
  }

  ConvertToCreateOrReplaceCampaignModel(): CreateOrReplaceCampaignModel {
    let result = new CreateOrReplaceCampaignModel();
    result.channel = this.allDataModel!.offersCreateViewModel!.channel;
    result.country = this.allDataModel!.offersCreateViewModel!.country;
    result.externalId = this.allDataModel!.offersCreateViewModel!.externalId;
    result.partner = this.allDataModel!.offersCreateViewModel!.partner;

    result.specialOfferCode = this.allDataModel!.offersCreateViewModel!.specialOfferCode;
    result.endDate = this.manageForm.value['endDate'];
    result.startDate = this.manageForm.value['startDate'];
    result.offers = this.MapOffers();

    return result;
  }

  MapOffers(): OfferModelApi[] {
    let result: OfferModelApi[] = [];
    let specialOffersFields: OffersCreateFields[] = [];
    specialOffersFields = this.manageForm.value['specialOffersFields']

    specialOffersFields.forEach((element, index) => {
      let item = new OfferModelApi();
      item.amount = +element.amount!;
      item.maxPrice = element.maxPrice == null || element.maxPrice == "" ? null : +element.maxPrice;
      item.minPrice = +element.minPrice!;
      item.financeMode = FinanceModesSpecialOffers[element!.financeMode! as keyof typeof FinanceModesSpecialOffers];//en minuscula
      item.fuelTypes = this.chips?.offerChips[index].fuels?.toString();
      item.location = this.chips?.offerChips[index].locations?.toString();
      item.make = element.make;
      item.model = this.chips?.offerChips[index].models?.toString();
      item.type = OfferType[element!.type! as keyof typeof OfferType];//en mayuscula
      item.texts = element.offersTextFields;

      result.push(item);
    });

    return result;
  }

  chips: Chips = new Chips();
  fillChips() {
    this.chips = new Chips();
    this.allDataModel?.offersCreateViewModel?.specialOffersFields.forEach(element => {
      let offer = new OfferChips();

      offer.fuels = element.fuelTypes == undefined || element.fuelTypes == "" ? [] : element.fuelTypes!.split(',')!;
      offer.models = element.model == undefined || element.model == "" ? [] : element.model!.split(',')!;
      offer.locations = element.location == undefined || element.location == "" ? [] : element.location!.split(',')!;

      this.chips?.offerChips.push(offer);
    });
  }
  getFormGroup(control:any) : FormGroup
  {
      return control as FormGroup;
  }
  onActionOnOffer(data:any) {
    switch(data.type)
    {
      case 'model':
          if(data.action==='add')
          {
            this.addModel(data.chipEvent,data.index);
          }
          else
          {
            this.removeModel(data.value,data.index);
          }
        break;
      case 'location':
        if(data.action==='add')
        {
            this.addLocation(data.chipEvent,data.index);
        }
        else
        {
          this.removeLocation(data.value,data.index);
        }
        break;
      case 'fuel':
        if(data.action==='add')
        {
            this.addFuel(data.chipEvent,data.index);
        }
        else
        {
          this.removeFuel(data.value,data.index);
        }
      break;
      case 'text':
        if(data.action==='add')
        {
           this.addText(data.index);
        }        
      break;
      case 'offer':
        if(data.action==='remove')
        {
           this.removeOffer(data.index);
        }  
      break;
    }   
    
  }
  onActionOnText(data:any) {
      this.removeText(data.offerIndex, data.textIndex);
  }
  
  ngOnDestroy(): void {
    if (this.sub)
      this.sub.unsubscribe();
    if (this.saveUpdateSub)
      this.saveUpdateSub.unsubscribe();
  }

  private removeText(offerIndex: number, textIndex: number): void {
    let specialOffersFieldsFA = this.textsArray(offerIndex);
    specialOffersFieldsFA.removeAt(textIndex);
  }
  private removeOffer(index: number): void {
    this.chips!.offerChips.splice(index, 1);
    this.OffersArray.removeAt(index);
  }
  private addText(offerIndex: number): void {
    let specialOffersFieldsFA = this.textsArray(offerIndex);
    specialOffersFieldsFA.push(this.buildText(this.specialOffersWizardService.emptyText()));
  }
  private addModel(event: MatChipInputEvent, index: number): void {
    const input = event.chipInput.inputElement;
    const value = event.value;

    if (this.chips!.offerChips.length == index)//new offer
    {
      let offer = new OfferChips();
      this.chips!.offerChips.push(offer);
    }

    if ((value || '').trim()) {
      if (this.chips!.offerChips[index]?.models == undefined)
        this.chips!.offerChips[index]!.models = [];
      this.chips!.offerChips[index]?.models?.push(value.trim());
    }

    if (input) {
      input.value = '';
    }
  }
  private removeModel(model: string, index: number): void {
    let offer = this.chips!.offerChips[index];
    const position = offer.models.indexOf(model);

    if (index >= 0) {
      offer.models.splice(position, 1);
    }
  }
  private addLocation(event: MatChipInputEvent, index: number): void {
    const input = event.chipInput.inputElement;
    const value = event.value;

    if (this.chips!.offerChips.length == index)//new offer
    {
      let offer = new OfferChips();
      this.chips!.offerChips.push(offer);
    }

    if ((value || '').trim()) {
      if (this.chips!.offerChips[index].locations == undefined)
        this.chips!.offerChips[index].locations = [];
      this.chips!.offerChips[index].locations.push(value.trim());
    }

    if (input) {
      input.value = '';
    }
  }
  private removeLocation(location: string, index: number): void {
    let offer = this.chips!.offerChips[index];
    const position = offer.locations.indexOf(location);

    if (index >= 0) {
      offer.locations.splice(position, 1);
    }
  }
  private addFuel(event: MatChipInputEvent, index: number): void {
    const input = event.chipInput.inputElement;
    const value = event.value;

    if (this.chips!.offerChips.length == index)//new offer
    {
      let offer = new OfferChips();
      this.chips!.offerChips.push(offer);
    }

    if ((value || '').trim()) {
      if (this.chips!.offerChips[index].fuels == undefined)
        this.chips!.offerChips[index].fuels = [];
      this.chips!.offerChips[index].fuels.push(value.trim());
    }

    if (input) {
      input.value = '';
    }
  }
  private removeFuel(fuel: string, index: number): void {
    let offer = this.chips!.offerChips[index];
    const position = offer.fuels.indexOf(fuel);

    if (index >= 0) {
      offer.fuels.splice(position, 1);
    }
  }
}


Necesito cubrir lo métodos:

buildOffersTextFieldsFromList, addOffer, getTextsFormGroupControls, onSubmit, CopyFormToAllDataModel, ConvertToCreateOrReplaceCampaignModel, MapOffers, fillChips y onActionOnOffer

Tengo esto:




import { ComponentFixture, TestBed, fakeAsync } from '@angular/core/testing';
import { DatePipe } from '@angular/common';
import { provideHttpClient, withInterceptorsFromDi } from '@angular/common/http';
import { provideHttpClientTesting } from '@angular/common/http/testing';
import { ActivatedRoute } from '@angular/router';
import { MsalService, MSAL_INSTANCE, MSAL_GUARD_CONFIG, MSAL_INTERCEPTOR_CONFIG } from '@azure/msal-angular';
import { of } from 'rxjs';
import { MSALGuardConfigFactory, MSALInstanceFactory, MSALInterceptorConfigFactory } from 'src/app/app.module';
import { ManageSpecialOffersWizardComponent } from './manage-special-offers-wizard.component';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
import { countryOperations } from 'src/app/admin-home/countries-data/countryOperations';
import { SpecialOffersWizardService } from '../special-offers-wizard.service';
import { OffersCreateFields, OffersTextsCreateFields } from '../special-offers-wizard';

describe('ManageSpecialOffersWizardComponent', () => {
  let component: ManageSpecialOffersWizardComponent;
  let fixture: ComponentFixture<ManageSpecialOffersWizardComponent>;

  beforeEach(async () => {
    let mockService = jasmine.createSpyObj(['emptyOffer','emptyText']);  
    mockService.saveUpdate$ = of({});
    let offersTextsCreateFields = new OffersTextsCreateFields();
    offersTextsCreateFields.culture = '';
    offersTextsCreateFields.disclaimer = '';
    offersTextsCreateFields.label = '';
    let offersCreateFields = new OffersCreateFields();
    offersCreateFields.amount = '';
    offersCreateFields.financeMode = '';
    offersCreateFields.fuelTypes = '';
    offersCreateFields.location = '';
    offersCreateFields.make = '';
    offersCreateFields.maxPrice = '';
    offersCreateFields.minPrice = '';
    offersCreateFields.model = '';
    offersCreateFields.type = '';
    mockService.emptyText.and.returnValue({offersTextsCreateFields});
    mockService.emptyOffer.and.returnValue({offersCreateFields});

    await TestBed.configureTestingModule({
      declarations: [ ManageSpecialOffersWizardComponent ],
      imports:[FormsModule, ReactiveFormsModule],
      providers: [ 
        DatePipe,     
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: of({ get: () => 'mockMarketplaceId' }),
            parent: {
                  data: of({ resolvedData: { allDataModel: {offersCreateViewModel:{error:null}}, error: null } })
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
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });  
});
