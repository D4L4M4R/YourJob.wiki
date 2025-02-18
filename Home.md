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
        this.initialData = {
            Title: "Sample Title",
            Year: "2023",
            Currency: "USD"
        };
        
        Object.entries(this.initialData).forEach(([key, value]) => {
            const metadata = MainDataMetadata.getMetadata(key as EnumMainData);
            if (!metadata) return; // No añadir si el atributo no está en el enum
            
            const validators = [];
            if (metadata.validators.required) validators.push(Validators.required);
            if (metadata.validators.min !== undefined) validators.push(Validators.min(metadata.validators.min));
            if (metadata.validators.max !== undefined) validators.push(Validators.max(metadata.validators.max));
            if (metadata.validators.pattern) validators.push(Validators.pattern(metadata.validators.pattern));
            
            this.customAttributes.push(this.fb.group({
                attribute: [key],
                value: [value, validators]
            }));
        });
    }

    addValueToList(): void {
        if (this.selectedValue) {
            const metadata = MainDataMetadata.getMetadata(this.selectedValue as EnumMainData);
            if (!metadata) return; // No añadir si el atributo no está en el enum
            
            const exists = this.customAttributes.controls.some(control => control.get('attribute')?.value === this.selectedValue);
            if (exists) {
                this.duplicateMessage = 'This attribute is already in the list.';
            } else {
                this.duplicateMessage = '';
                const validators = [];
                if (metadata.validators.required) validators.push(Validators.required);
                if (metadata.validators.min !== undefined) validators.push(Validators.min(metadata.validators.min));
                if (metadata.validators.max !== undefined) validators.push(Validators.max(metadata.validators.max));
                if (metadata.validators.pattern) validators.push(Validators.pattern(metadata.validators.pattern));
                
                this.customAttributes.push(this.fb.group({ attribute: [this.selectedValue], value: ['', validators] }));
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
