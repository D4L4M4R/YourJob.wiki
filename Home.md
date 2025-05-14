Perfecto, los datos principales ya cambian con el refresh. Pero el resto de datos no.
Te paso el html completo del componente:

<div class="grid-content"
     *ngIf="campaignDetail">
  <div class="omega-search-nav">
    <div class="nav-content">
      <h2><small *ngIf="campaignDetail.draft"> &nbsp;<span class="bi bi-pencil-square"></span></small>
        {{campaignDetail.draft?'Draft Modification':'Campaign Modification'}} <label
               class="badge text-bg-success">{{campaignDetail.campaignStatus}}
          {{(campaignDetail.sold?"-SOLD":"")}}</label>

      </h2>
    </div>
    <div class="nav-buttons">
      <a (click)="onCallAPI()"
         *ngIf="hasModificationPermission"
         title="Send changes to API"
         class="btn btn-info btn-sm float-right report-button"><i class="float-left bi bi-send"></i>&nbsp;<span
              class="float-left d-none d-lg-block d-xl-block">&nbsp;Send Global Changes</span></a>
      <a (click)="onPatchDraft()"
         *ngIf="campaignDetail.draft"
         class="btn btn-info btn-sm float-right report-button"><i class="float-left bi bi-pencil-square"></i><span
              class="float-left d-none d-lg-block d-xl-block">&nbsp;Publish Draft</span></a>
      <a (click)="onBack()"
         class="btn btn-info btn-sm float-right report-button"><i class="float-left bi bi-arrow-left"></i><span
              class="float-left d-none d-lg-block d-xl-block">&nbsp;Back</span></a>
    </div>
  </div>
  <div class="grid-content">
    <div class="row">
      <div class="col-sm-10">
        <div class="row">
          <div class="col-12">
            <h2><label>{{carData?.modelName}} {{carData?.brand}}
                <small>{{carData?.engineType}}</small>
              </label></h2>
          </div>
          <div class="col-6">
            <h5>Country Campaign Id</h5>
            <p><label class="badge text-bg-info"
                     title="country id">{{campaignDetail.campaignId}}</label></p>
          </div>
          <div class="col-6">
            <h5 *ngIf="!campaignDetail.draft">Marketplace(s) Status <i class="bi bi-exclamation-square-fill"
                 *ngIf="!correctCampaignStatus"
                 title="Please make sure the current status is correct"></i>
              <a *ngIf="!campaignDetail.draft"
                 (click)="refresh()"
                 title="Refresh status"
                 aria-label="Refresh status"
                 class="btn btn-sm btn-outline-secondary ms-2 py-0 px-2 align-middle d-inline-flex align-items-center"
                 style="font-size: 0.75rem;">
                <i class="bi bi-arrow-clockwise me-1">Refresh</i>
              </a>
            </h5>

            <h5 *ngIf="campaignDetail.draft">Marketplace(s) Status (Waiting to publish draft)</h5>
            <ng-container *ngFor="let mk of campaignDetail.campaignMarketplaces">
              <ul>
                <li>
                  {{mk.marketplaceId}} - {{mk.status}}
                </li>
              </ul>
            </ng-container>
          </div>
          <div class="col-12">
            <h5>Description</h5>
            <p><label title="description">{{carI18?.description}}</label></p>
          </div>
          <div class="col-12">
            <p><label title="location"><i class="bi bi-geo-alt-fill"></i> {{campaignDetail.location}}</label></p>
          </div>
        </div>
      </div>
      <div class="col-sm-2 d-none d-sm-none d-md-block text-right row">
        <pm-carrusel [images]="images"></pm-carrusel>
      </div>
    </div>
    <div class="row"
         *ngIf="campaignDetail">
      <div class="clearfix">
        <nav mat-tab-nav-bar
             [tabPanel]="tabPanel">
          <a mat-tab-link
             [routerLink]="['metadata']"
             [queryParams]="queryParams"
             routerLinkActive
             #rla1="routerLinkActive"
             [active]="rla1.isActive">
            Metadata
          </a>
          <a mat-tab-link
             [routerLink]="['pricings']"
             [queryParams]="queryParams"
             routerLinkActive
             #rla2="routerLinkActive"
             [active]="rla2.isActive">
            Pricings
          </a>
          <a mat-tab-link
             [routerLink]="['images']"
             [queryParams]="queryParams"
             routerLinkActive
             #rla3="routerLinkActive"
             [active]="rla3.isActive">
            Images
          </a>
        </nav>
        <mat-tab-nav-panel #tabPanel>
          <router-outlet></router-outlet>
        </mat-tab-nav-panel>
      </div>
    </div>
  </div>
</div>

El module ya lo tienes porque ya te lo pasé.
Este es uno de los componentes child que invoca en el router-outlet:

import {
  Component,
  OnDestroy,
  OnInit,
} from '@angular/core';
import {
  FormBuilder,
  FormControl,
  Validators,
} from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { ActivatedRoute } from '@angular/router';
import { MapperCampaignDataService } from '../../mapper-campaign-data-service';
import { MainData } from '../../campaign-modification-entity';
import { CanComponentDeactivate } from '../secondary-data.guard';
import { DatePipe } from '@angular/common';
import { MasterData } from 'src/app/masterData/masterData';
import {
  CampaignModificationFormStatusService,
  TabType,
} from '../../campaign-modification-form-status.service';
import { FieldType } from 'src/app/enums/enumFieldType';
import {
  dateValidator,
  yearOrYearRangeValidator,
  yearValidator,
} from 'src/app/shared/validators/date-validator';
import { vatValidator } from "src/app/shared/validators/vatValidator";
import { CampaignModificationSectionBase } from '../campaign-modification-section-base';
import { decimalValidator } from 'src/app/shared/validators/decimal-validator';
import { CampaignModificationMapperService } from '../../campaign-modification-mapper.service';
import { CampaignModificationService } from '../../campaign-modification.service';
import { AuthService } from 'src/app/core/auth.service';
import { PolicyTypes } from 'src/app/core/common';

@Component({
  selector: 'pm-main-data',
  templateUrl: './main-data.component.html',
})
export class MainDataComponent
  extends CampaignModificationSectionBase
  implements CanComponentDeactivate, OnInit, OnDestroy {
  panelMainOpenState: boolean = true;
  panelParentInfoOpenState: boolean = true;
  panelRelatedOpenState: boolean = true;
  panelVariationsOpenState: boolean = true;
  panelOtherInfoOpenState: boolean = true;

  currencyUnits: MasterData[] = [];
  locationMasterData: MasterData[] = [];
  horsePowerUnits: MasterData[] = [];
  engineDisplacementUnits: MasterData[] = [];
  cO2EmissionUnits: MasterData[] = [];
  accelerationUnits: MasterData[] = [];
  maximumSpeedUnits: MasterData[] = [];
  fuelCapacityUnits: MasterData[] = [];
  fuelEconomyCityUnits: MasterData[] = [];
  fuelEconomyHighwayUnits: MasterData[] = [];
  fuelEconomyCombinedUnits: MasterData[] = [];
  itemDimensionsUnits: MasterData[] = [];
  itemWeightUnits: MasterData[] = [];
  interiorColorMasterData: MasterData[] = [];
  colorNameMasterData: MasterData[] = [];
  transmissionTypeMasterData: MasterData[] = [];
  fuelTypeMasterData: MasterData[] = [];
  bodyStyleMasterData: MasterData[] = [];
  driveSystemMasterData: MasterData[] = [];
  brandMasterData: MasterData[] = [];
  euEnergyLabelEfficiencyClassMasterData: MasterData[] = [];
  environmentalDescriptionMasterData: MasterData[] = [];
  constructor(
    private fb: FormBuilder,
    authService: AuthService,
    route: ActivatedRoute,
    undoService: MapperCampaignDataService,
    campaignModificationFormStatusService: CampaignModificationFormStatusService,
    campaignModificationService: CampaignModificationService,
    campaignModificationMapperService: CampaignModificationMapperService,
    dialog: MatDialog,
    datePipe: DatePipe
  ) {
    super(
      dialog,
      campaignModificationFormStatusService,
      campaignModificationService,
      campaignModificationMapperService,
      route,
      undoService,
      datePipe,
      TabType.Metadata,
      authService
    );
    this.initForm();
  }
  protected initForm() {
    this.parentForm = this.fb.group({
      //Main
      description: [null, [Validators.required]],
      title: [null, [Validators.required]],
      currency: [null, [Validators.required]],
      vat: [null, [Validators.required, vatValidator()]],
      location: [''],

      //Parent info
      brand: [null, [Validators.required]],
      year: [null, [Validators.required, yearValidator()]],
      modelName: [null, [Validators.required]],
      bodyStyle: [null, [Validators.required]],
      driveSystem: [null, [Validators.required]],
      engineDisplacement: [null, [Validators.required]],
      fuelType: [null, [Validators.required]],
      maximumHorsepower: [null, [Validators.required]],
      maximumOutputPower: [null, [Validators.required]],
      modelYearRange: [null, [Validators.required]],
      transmissionType: [null, [Validators.required]],
      model: [null],

      //Variations
      configuration: [null, [Validators.required]],
      colorMap: [null, [Validators.required]],
      colorName: [null, [Validators.required]],
      engineType: [null, [Validators.required]],

      //Other required info
      cO2Emission: [null],
      maximumSpeed: [null],
      environmentalDescription: [null],
      euEnergyLabelEfficiencyClass: [''],
      fuelCapacity: [null],
      fuelEconomyCity: [null],
      fuelEconomyHighway: [null],
      fuelEconomyCombined: [null],
      itemDimensions: [null],
      itemHeight: [null, [decimalValidator(true)]],
      itemLength: [null, [decimalValidator(true)]],
      itemWidth: [null, [decimalValidator(true)]],
      itemWeight: [null],
      insuranceGroup: [null],
      maximumCompatibleNumberSeats: [null, [decimalValidator(true)]],
      numberOfDoors: [null, [decimalValidator(true)]],
      seatMaterial: [null],
      acceleration: [null],
    });
    this.checkManagementPolicy();
  }

  isRequired(field: string): boolean {
    return (this.parentForm.get(field) as FormControl).hasValidator(
      Validators.required
    );
  }
  onManageAllPanels() {
    if (this.panelMainOpenState || this.panelParentInfoOpenState || this.panelRelatedOpenState || this.panelVariationsOpenState || this.panelOtherInfoOpenState) {
      this.panelMainOpenState = false;
      this.panelParentInfoOpenState = false;
      this.panelRelatedOpenState = false;
      this.panelVariationsOpenState = false;
      this.panelOtherInfoOpenState = false;
    }
    else {
      this.panelMainOpenState = true;
      this.panelParentInfoOpenState = true;
      this.panelRelatedOpenState = true;
      this.panelVariationsOpenState = true;
      this.panelOtherInfoOpenState = true;
    }
  }

  assignEnvironmentalDescription($event: string) {
    if (this.parentForm.value.environmentalDescription !== $event) {
      this.parentForm.value.environmentalDescription = $event;
    }
  }
  assignLocation($event: string) {
    if (this.parentForm.value.location !== $event) {
      this.parentForm.value.location = $event;
    }
  }

  protected onSubmit(): boolean {
    if (this.parentForm?.valid) {
      const formValues = this.parentForm.value;
      let dataAux = new MainData(
        formValues.description,
        formValues.title,
        formValues.currency,
        formValues.vat,
        formValues.location,
        formValues.brand,
        formValues.year,
        formValues.modelName,
        formValues.bodyStyle,
        formValues.driveSystem,
        formValues.engineDisplacement?.unit,
        formValues.engineDisplacement?.value,
        formValues.fuelType,
        formValues.maximumHorsepower?.unit,
        formValues.maximumHorsepower?.value,
        formValues.maximumOutputPower,
        formValues.modelYearRange,
        formValues.transmissionType,
        formValues.model,
        formValues.configuration,
        formValues.colorMap?.value,
        formValues.colorMap?.masterData,
        formValues.colorName?.value,
        formValues.colorName?.masterData,
        formValues.engineType,
        formValues.cO2Emission?.unit,
        formValues.cO2Emission?.value,
        formValues.maximumSpeed?.unit,
        formValues.maximumSpeed?.value,
        formValues.environmentalDescription,
        formValues.euEnergyLabelEfficiencyClass,
        formValues.fuelCapacity?.unit,
        formValues.fuelCapacity?.value,
        formValues.fuelEconomyCity?.unit,
        formValues.fuelEconomyCity?.value,
        formValues.fuelEconomyHighway?.unit,
        formValues.fuelEconomyHighway?.value,
        formValues.fuelEconomyCombined?.unit,
        formValues.fuelEconomyCombined?.value,
        formValues.itemDimensions,
        formValues.itemHeight,
        formValues.itemLength,
        formValues.itemWidth,
        formValues.itemWeight?.unit,
        formValues.itemWeight?.value,
        formValues.insuranceGroup,
        formValues.maximumCompatibleNumberSeats,
        formValues.numberOfDoors,
        formValues.seatMaterial,
        formValues.acceleration?.unit,
        formValues.acceleration?.value,
      );

      if (this.campaignDetailResolved && this.campaignDetailResolved.campaignModificationEntity?.mainData) {
        this.campaignDetailResolved.campaignModificationEntity.mainData = {
          ...dataAux,
        };   
        this.markPristine(false);
        return true;
      } else {
        console.error('No main data to store');
      }

    } else {
      this.markAllAsTouched();
      console.log(this.parentForm);
    }
    return false;
  }
  protected loadInitialInformation() {
    if (
      this.campaignDetailResolved?.campaignModificationEntity?.mainData
    ) {
      let mainData = this.campaignDetailResolved.campaignModificationEntity.mainData;
      this.parentForm.patchValue({
        acceleration: { value: mainData.accelerationValue, unit: mainData.accelerationUnit },
        description: mainData.description,
        title: mainData.title,
        currency: mainData.currency,
        vat: mainData.vat,
        location: mainData.location,
        brand: mainData.brand,
        year: mainData.year,
        modelName: mainData.modelName,
        bodyStyle: mainData.bodyStyle,
        driveSystem: mainData.driveSystem,
        engineDisplacement: {
          value: mainData.engineDisplacementValue,
          unit: mainData.engineDisplacementUnit,
        },
        fuelType: mainData.fuelType,
        maximumHorsepower: {
          value: mainData.maximumHorsepowerValue,
          unit: mainData.maximumHorsepowerUnit,
        },
        maximumOutputPower: mainData.maximumOutputPower,
        modelYearRange: mainData.modelYearRange,
        transmissionType: mainData.transmissionType,
        model: mainData.model,
        configuration: mainData.configuration,
        colorMap: {
          value: mainData.colorMap,
          masterData: mainData.interiorColor,
        },
        colorName: {
          value: mainData.colorName,
          masterData: mainData.interiorColorName,
        },
        engineType: mainData.engineType,
        cO2Emission: {
          value: mainData.cO2EmissionValue,
          unit: mainData.cO2EmissionUnit,
        },
        maximumSpeed: {
          value: mainData.maximumSpeedValue,
          unit: mainData.maximumSpeedUnit,
        },
        environmentalDescription: mainData.environmentalDescription,
        euEnergyLabelEfficiencyClass: mainData.euEnergyLabelEfficiencyClass,
        fuelCapacity: {
          value: mainData.fuelCapacityValue,
          unit: mainData.fuelCapacityUnit,
        },
        fuelEconomyCity: {
          value: mainData.fuelEconomyCityValue,
          unit: mainData.fuelEconomyCityUnit,
        },
        fuelEconomyHighway: {
          value: mainData.fuelEconomyHighwayValue,
          unit: mainData.fuelEconomyHighwayUnit,
        },
        fuelEconomyCombined: {
          value: mainData.fuelEconomyCombinedValue,
          unit: mainData.fuelEconomyCombinedUnit,
        },
        itemDimensions: mainData.itemDimensions,
        itemHeight: mainData.itemHeight,
        itemLength: mainData.itemLength,
        itemWidth: mainData.itemWidth,
        itemWeight: {
          value: mainData.itemWeightValue,
          unit: mainData.itemWeightUnit,
        },
        insuranceGroup: mainData.insuranceGroup,
        maximumCompatibleNumberSeats: mainData.maximumCompatibleNumberSeats,
        numberOfDoors: mainData.numberOfDoors,
        seatMaterial: mainData.seatMaterial
      });
      if (this.campaignDetailResolved?.masterData) {
        let masterData = this.campaignDetailResolved?.masterData;
        let myMasterData = masterData[TabType.Metadata];
        this.currencyUnits = myMasterData.filter(
          (p) => p.field === FieldType[FieldType.currency]
        );
        this.locationMasterData = myMasterData.filter(
          (p) => p.field === FieldType[FieldType.location]
        );
        this.horsePowerUnits = [
          { code: '', field: '', id: '', value: 'CV', tenant: '' },
        ];
        this.engineDisplacementUnits = myMasterData.filter(
          (p) =>
            p.field === FieldType[FieldType.engine_displacement_unit_of_measure]
        );
        this.cO2EmissionUnits = myMasterData.filter(
          (p) => p.field === FieldType[FieldType.co2_emission_unit_of_measure]
        );
        this.accelerationUnits = myMasterData.filter(p => p.field === FieldType[FieldType.acceleration_unit_of_measure]);
        this.maximumSpeedUnits = myMasterData.filter(
          (p) => p.field === FieldType[FieldType.maximum_speed_unit_of_measure]
        );
        this.fuelCapacityUnits = myMasterData.filter(
          (p) => p.field === FieldType[FieldType.fuel_capacity_unit_of_measure]
        );
        this.fuelEconomyCityUnits = myMasterData.filter(
          (p) =>
            p.field === FieldType[FieldType.fuel_economy_city_unit_of_measure]
        );
        this.fuelEconomyHighwayUnits = myMasterData.filter(
          (p) =>
            p.field === FieldType[FieldType.fuel_economy_highway_unit_of_measure]
        );
        this.fuelEconomyCombinedUnits = myMasterData.filter(
          (p) =>
            p.field === FieldType[FieldType.fuel_economy_combined_unit_of_measure]
        );
        this.itemDimensionsUnits = myMasterData.filter(
          (p) => p.field === FieldType[FieldType.item_dimensions_unit_of_measure]
        );
        this.itemWeightUnits = myMasterData.filter(
          (p) => p.field === FieldType[FieldType.item_weight_unit_of_measure]
        );
        this.interiorColorMasterData = myMasterData.filter(
          (p) => p.field === FieldType[FieldType.interior_color_map]
        );
        this.colorNameMasterData = myMasterData.filter(
          (p) => p.field === FieldType[FieldType.color_map]
        );
        this.transmissionTypeMasterData = myMasterData.filter(
          (p) => p.field === FieldType[FieldType.transmission_type]
        );
        this.fuelTypeMasterData = myMasterData.filter(
          (p) => p.field === FieldType[FieldType.fuel_type]
        );
        this.bodyStyleMasterData = myMasterData.filter(
          (p) => p.field === FieldType[FieldType.body_style]
        );
        this.driveSystemMasterData = myMasterData.filter(
          (p) => p.field === FieldType[FieldType.drive_system]
        );
        this.brandMasterData = myMasterData.filter(
          (p) => p.field === FieldType[FieldType.brand]
        );
        this.euEnergyLabelEfficiencyClassMasterData = myMasterData.filter(
          (p) => p.field === FieldType[FieldType.eu_energy_label_efficiency_class]
        );
        this.environmentalDescriptionMasterData = myMasterData.filter(
          (p) => p.field === FieldType[FieldType.environmentalDescription]
        );
      }
    }
  }
}

Este es el componente base del que hereda:

import { Directive, HostListener } from "@angular/core";
import { FormGroup } from "@angular/forms";
import { MatDialog } from "@angular/material/dialog";
import { Observable, of } from "rxjs";
import { CampaignModificationFormStatusService, TabType } from "../campaign-modification-form-status.service";
import { ActivatedRoute } from "@angular/router";
import { MapperCampaignDataService } from "../mapper-campaign-data-service";
import { DatePipe } from "@angular/common";
import { CampaignModificationService } from "../campaign-modification.service";
import { CampaignModificationMapperService } from "../campaign-modification-mapper.service";
import { CampaignModificationGlobalSectionBase } from "./campaign-modification-global-section-base";
import { AuthService } from "src/app/core/auth.service";
import { PolicyTypes } from "src/app/core/common";
import { BreadcrumbService } from "src/app/shared/breadcrumb/breadcrumbService";

@Directive()
export abstract class CampaignModificationSectionBase extends CampaignModificationGlobalSectionBase {
       
    parentForm!: FormGroup;
    protected parentValid : boolean = true;
    constructor(dialog: MatDialog,
        campaignModificationFormStatusService: CampaignModificationFormStatusService,
        campaignModificationService: CampaignModificationService,
        campaignModificationMapperService : CampaignModificationMapperService,
        route: ActivatedRoute,
        private undoService: MapperCampaignDataService,        
        datePipe: DatePipe,
        tabType: TabType,
        authService: AuthService) {
        super(dialog,campaignModificationFormStatusService,campaignModificationService,campaignModificationMapperService,
          route,datePipe,tabType,2,authService);
    }
    @HostListener('window:beforeunload', ['$event'])
    unloadNotification($event: any): void {
      if (this.parentForm.dirty) {
        $event.returnValue = true;
      }
    }
    override ngOnInit(): void {
      super.ngOnInit();
        this.sub2 = this.parentForm.statusChanges.subscribe(status => {
            this.markDirty(true);
            this.parentValid = this.parentForm.valid;
        }) 
    }
    override ngOnDestroy(): void {  
      super.ngOnDestroy();      
        if (this.sub2)
            this.sub2.unsubscribe();        
    }   
    protected onUndoChanges(): void {
        if (this.campaignDetailResolved) {
            this.undoService.UndoSecondaryInfo(this.campaignDetailResolved);
            this.loadInitialInformation();
            this.markPristine(true);            
        }
    }
    protected markDirty(markTouched:boolean) {
        this.parentForm.markAsDirty();
        if(markTouched)
            this.campaignModificationFormStatusService.setFormStatuses(this.tabType, true);
    }
    protected markPristine(markTouched:boolean) {
      this.parentForm.markAsPristine();   
      if(markTouched)
          this.campaignModificationFormStatusService.setFormStatuses(this.tabType, false);     
    }
    protected markAllAsTouched() {
        if (this.parentForm) {
            Object.keys(this.parentForm.controls).forEach(field => {
                const control = this.parentForm.get(field);
                control?.markAsTouched({ onlySelf: true });
            });
            if (this.unitOfMeasureControls)
                this.unitOfMeasureControls.forEach(c => c.markAsTouched());
            if (this.listControls)
                this.listControls.forEach(c => c.markAsTouched());
            if (this.listCommaControls)
                this.listCommaControls.forEach(c => c.markAsTouched());
            if (this.listTextWithMaster)
                this.listTextWithMaster.forEach(c => c.markAsTouched());
            if (this.maintenance)
                this.maintenance.forEach(c => c.markAsTouched());
            if (this.ca)
                this.ca.forEach(c => c.markAsTouched());
            if(this.options)
                this.options.forEach(c => c.markAsTouched());
            if (this.bp)
              this.bp.forEach(c => c.markAsTouched());
            if (this.bp2)
                this.bp2.forEach(c => c.markAsTouched());
        }
    }
    canDeactivate(): Observable<boolean> {
         if(this.hasModificationPermission())
             return this.canDeactivateBase(this.parentForm.valid,this.parentForm.enabled);
         else
            return of(true);
    }    

    protected checkManagementPolicy(){
        if(!this.hasModificationPermission())
            this.parentForm.disable();
    }
    
}

Por qué cuando cambio los datos del padre, los datos de los componentes hijos no se refrescan?