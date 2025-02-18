export enum EnumMainData {
   Description = "description",
   Title = "title",
   Currency = "currency",
   Vat = "vat",
   Location = "location",
   Brand = "brand",
   Year = "year",
   ModelName = "modelName",
   BodyStyle = "bodyStyle",
   DriveSystem = "driveSystem",
   EngineDisplacementUnit = "engineDisplacementUnit",
   EngineDisplacementValue = "engineDisplacementValue",
   FuelType = "fuelType",
   MaximumHorsepowerUnit = "maximumHorsepowerUnit",
   MaximumHorsepowerValue = "maximumHorsepowerValue",
   MaximumOutputPower = "maximumOutputPower",
   ModelYearRange = "modelYearRange",
   TransmissionType = "transmissionType",
   Model = "model",
   Configuration = "configuration",
   ColorMap = "colorMap",
   InteriorColor = "interiorColor",
   ColorName = "colorName",
   InteriorColorName = "interiorColorName",
   EngineType = "engineType",
   CO2EmissionUnit = "cO2EmissionUnit",
   CO2EmissionValue = "cO2EmissionValue",
   MaximumSpeedUnit = "maximumSpeedUnit",
   MaximumSpeedValue = "maximumSpeedValue",
   EnvironmentalDescription = "environmentalDescription",
   EU_EnergyLabelEfficiencyClass = "euEnergyLabelEfficiencyClass",
   FuelCapacityUnit = "fuelCapacityUnit",
   FuelCapacityValue = "fuelCapacityValue",
   FuelEconomyCityUnit = "fuelEconomyCityUnit",
   FuelEconomyCityValue = "fuelEconomyCityValue",
   FuelEconomyHighwayUnit = "fuelEconomyHighwayUnit",
   FuelEconomyHighwayValue = "fuelEconomyHighwayValue",
   FuelEconomyCombinedUnit = "fuelEconomyCombinedUnit",
   FuelEconomyCombinedValue = "fuelEconomyCombinedValue",
   ItemDimensions = "itemDimensions",
   ItemHeight = "itemHeight",
   ItemLength = "itemLength",
   ItemWidth = "itemWidth",
   ItemWeightUnit = "itemWeightUnit",
   ItemWeightValue = "itemWeightValue",
   InsuranceGroup = "insuranceGroup",
   MaximumCompatibleNumberSeats = "maximumCompatibleNumberSeats",
   NumberOfDoors = "numberOfDoors",
   SeatMaterial = "seatMaterial",
   AccelerationUnit = "accelerationUnit",
   AccelerationValue = "accelerationValue"
}

export class MainDataMetadata {
   constructor(
      public description: string,
      public type: 'string' | 'number' | 'date' | 'textarea',
      public validators: { required?: boolean; min?: number; max?: number; pattern?: RegExp } = {}
   ) {}

   public static Metadata: Record<EnumMainData, MainDataMetadata> = Object.keys(EnumMainData).reduce((acc, key) => {
      acc[EnumMainData[key as keyof typeof EnumMainData]] = new MainDataMetadata(key, "string");
      return acc;
   }, {} as Record<EnumMainData, MainDataMetadata>);

   public static GetMetadata(field: EnumMainData): MainDataMetadata | null {
      return this.Metadata[field] || null;
   }
}

<mat-autocomplete #auto="matAutocomplete">
    <mat-option *ngFor="let option of Object.values(EnumMainData).sort((a, b) => a.localeCompare(b))" [value]="option" class="autocomplete-option">
        {{ MainDataMetadata.GetMetadata(option)?.description }}
    </mat-option>
</mat-autocomplete>

<div class="col">
    <div class="d-inline-block p-2">
        <label>Search for an attribute to customize its value</label>
        <input type="text"
               class="form-control autocomplete-input"
               matInput
               [(ngModel)]="selectedValue"
               [matAutocomplete]="auto">
        <mat-autocomplete #auto="matAutocomplete">
            <mat-option *ngFor="let option of enumOptions"
                        [value]="option"
                        class="autocomplete-option">
                {{option}}
            </mat-option>
        </mat-autocomplete>
    </div>
    <div class="d-inline-block p-2">
        <button class="btn btn-outline-primary"
                type="button"
                (click)="addValueToList()">
            Add
        </button>
    </div>
</div>

<table class="table table-borderless">
    <tbody>
        <tr *ngFor="let control of customAttributes.controls; let i=index" [formGroup]="control">
            <td>
                <input type="text" class="form-control" formControlName="attribute">
            </td>
            <td>
                <button type="button" class="btn btn-toolbar text-danger" (click)="removeAttribute(i)">
                    <span class="bi bi-x-square"></span>
                </button>
            </td>
        </tr>
    </tbody>
</table>

export class MarketplaceMetadataComponent {
    selectedValue: string = '';
    enumOptions = Object.values(EnumMainData).sort((a, b) => a.localeCompare(b));
    parentForm: FormGroup;
    customAttributes: FormArray;

    constructor(private fb: FormBuilder) {
        this.parentForm = this.fb.group({
            customAttributes: this.fb.array([])
        });
        this.customAttributes = this.parentForm.get('customAttributes') as FormArray;
    }

    addValueToList(): void {
        if (this.selectedValue) {
            this.customAttributes.push(this.fb.group({
                attribute: [this.selectedValue]
            }));
            this.selectedValue = '';
        }
    }

    removeAttribute(index: number): void {
        this.customAttributes.removeAt(index);
    }
}
