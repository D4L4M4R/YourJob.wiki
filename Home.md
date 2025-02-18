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

export class MarketplaceMetadataComponent {
    @Input() initialData: Record<string, string> = {};
    selectedValue: string = '';
    enumOptions = Object.values(EnumMainData).sort((a, b) => a.localeCompare(b));
    customAttributes = this.fb.array([]);
    duplicateMessage: string = '';

    constructor(private fb: FormBuilder) {}

    ngOnInit(): void {
        this.loadInitialData();
    }

    loadInitialData(): void {
        Object.entries(this.initialData).forEach(([key, value]) => {
            this.customAttributes.push(this.fb.group({ attribute: [key], value: [value] }));
        });
    }

    addValueToList(): void {
        if (this.selectedValue) {
            const exists = this.customAttributes.controls.some(control => control.get('attribute')?.value === this.selectedValue);
            if (exists) {
                this.duplicateMessage = 'This attribute is already in the list.';
            } else {
                this.duplicateMessage = '';
                this.customAttributes.push(this.fb.group({ attribute: [this.selectedValue], value: [''] }));
                this.selectedValue = '';
            }
        }
    }

    removeAttribute(index: number): void {
        this.customAttributes.removeAt(index);
    }

    sendToApi(): void {
        const dictionary: Record<string, string> = {};
        this.customAttributes.controls.forEach(control => {
            dictionary[control.get('attribute')?.value] = control.get('value')?.value;
        });
        console.log('Sending to API:', dictionary);
    }
}

<mat-autocomplete #auto="matAutocomplete">
    <mat-option *ngFor="let option of enumOptions" [value]="option" class="autocomplete-option">
        {{ option }}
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
    </div>
    <div class="d-inline-block p-2">
        <button class="btn btn-outline-primary" type="button" (click)="addValueToList()">
            Add
        </button>
    </div>
</div>

<div *ngIf="duplicateMessage" class="text-danger">
    {{ duplicateMessage }}
</div>

<table class="table table-borderless">
    <tbody>
        <tr *ngFor="let control of customAttributes.controls; let i = index" [formGroup]="control">
            <td>
                <label>{{ control.get('attribute')?.value }}</label>
            </td>
            <td>
                <input type="text" class="form-control" formControlName="value">
            </td>
            <td>
                <button type="button" class="btn btn-toolbar text-danger" (click)="removeAttribute(i)">
                    <span class="bi bi-x-square"></span>
                </button>
            </td>
        </tr>
    </tbody>
</table>

<div class="p-2">
    <button class="btn btn-primary" type="button" (click)="sendToApi()">
        Send
    </button>
</div>
