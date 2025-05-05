Cómo cambio el 10 de aquí:

get isCustomAttributesSelected(): boolean {
    return this.formGroup.get('code')?.value == 10;
  }

Para usar el enum siguiente?

export enum EnumRestrictions {
  MaximumCompatibleNumberSeats = 1,
  NumberOfDoors = 2,
  Location = 3,
  DimensionUnit = 4,
  WeightUnit = 5,
  CO2Unit = 6,
  FuelEconomyUnit = 7,
  FuelCombinedUnit = 8,
  FuelHighwayUnit = 9,
  CustomAttributes = 10
}