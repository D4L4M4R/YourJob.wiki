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
    AccelerationValue = "accelerationValue",
}

export class MainDataMetadata {
    constructor(
        public description: string,
        public type: 'string' | 'number' | 'date' | 'textarea',
        public validators: { required?: boolean; min?: number; max?: number; pattern?: RegExp } = {}
    ) { }

    public static Description: MainDataMetadata = new MainDataMetadata("Description", "textarea");
    public static Title: MainDataMetadata = new MainDataMetadata("Title", "string", { required: true });
    public static Currency: MainDataMetadata = new MainDataMetadata("Currency", "string", { required: true });
    public static Vat: MainDataMetadata = new MainDataMetadata("VAT", "number", { min: 0, max: 100 });
    public static Year: MainDataMetadata = new MainDataMetadata("Year", "number", { min: 1900, max: new Date().getFullYear() });
    public static EngineDisplacementValue: MainDataMetadata = new MainDataMetadata("Engine Displacement", "number", { min: 500, max: 8000 });
    public static MaximumHorsepowerValue: MainDataMetadata = new MainDataMetadata("Max Horsepower", "number", { min: 50, max: 2000 });
    public static MaximumSpeedValue: MainDataMetadata = new MainDataMetadata("Max Speed", "number", { min: 50, max: 400 });
    public static AccelerationValue: MainDataMetadata = new MainDataMetadata("Acceleration", "number", { min: 0, max: 20 });
    public static FuelType: MainDataMetadata = new MainDataMetadata("Fuel Type", "string", { required: true });
    public static Model: MainDataMetadata = new MainDataMetadata("Model", "string", { required: true });
    public static SeatMaterial: MainDataMetadata = new MainDataMetadata("Seat Material", "string");
    public static NumberOfDoors: MainDataMetadata = new MainDataMetadata("Number of Doors", "number", { min: 2, max: 5 });
    // public static Location: undefined;
    // public static Brand: undefined;
    // public static ModelName: undefined;
    // public static BodyStyle: undefined;
    // public static DriveSystem: undefined;
    // public static EngineDisplacementUnit: undefined;
    // public static MaximumHorsepowerUnit: undefined;
    // public static MaximumOutputPower: undefined;
    // public static ModelYearRange: undefined;
    // public static TransmissionType: undefined;
    // public static Configuration: undefined;
    // public static ColorMap: undefined;
    // public static InteriorColor: undefined;
    // public static ColorName: undefined;
    // public static InteriorColorName: undefined;
    // public static EngineType: undefined;
    // public static CO2EmissionUnit: undefined;
    // public static CO2EmissionValue: undefined;
    // public static MaximumSpeedUnit: undefined;
    // public static EnvironmentalDescription: undefined;
    // public static EU_EnergyLabelEfficiencyClass: undefined;
    // public static FuelCapacityUnit: undefined;
    // public static FuelCapacityValue: undefined;
    // public static FuelEconomyCityUnit: undefined;
    // public static FuelEconomyCityValue: undefined;
    // public static FuelEconomyHighwayUnit: undefined;
    // public static FuelEconomyHighwayValue: undefined;
    // public static FuelEconomyCombinedUnit: undefined;
    // public static FuelEconomyCombinedValue: undefined;
    // public static ItemDimensions: undefined;
    // public static ItemHeight: undefined;
    // public static ItemLength: undefined;
    // public static ItemWidth: undefined;
    // public static ItemWeightUnit: undefined;
    // public static ItemWeightValue: undefined;
    // public static InsuranceGroup: undefined;
    // public static MaximumCompatibleNumberSeats: undefined;
    // public static AccelerationUnit: undefined;
}



<mat-autocomplete #auto="matAutocomplete">
                                    <mat-option value="Opcion 1"
                                                class="autocomplete-option">
                                        Opcion 1
                                    </mat-option>
                                    <mat-option value="Opcion 2"
                                                class="autocomplete-option">
                                        Opcion 2
                                    </mat-option>
                                    <!-- <mat-option *ngFor="let option of elementsFiltered | async"
                                        [value]="option.value"
                                        class="autocomplete-option">
                                {{option.value}}
                            </mat-option> -->
                                </mat-autocomplete>