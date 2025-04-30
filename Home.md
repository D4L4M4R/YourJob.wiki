He convertido un json en un typescript para revisar las propiedades que tengo que pasar a la api y este es el typescript que me ha generado:

export interface Root {
  i18NItems: I18Nitem[]
  campaignId: string
  asin: any
  countrySource: string
  actualStock: number
  actualCountryStock: number
  launchDate: string
  dueDate: string
  marketplaceId: string
  secondaryMarketplaces: string[]
  pricings: any[]
  salePrices: SalePrice[]
  loanPrices: any[]
  initialStock: number
  defaultPricingId: string
  draft: boolean
  location: string
  partnerBrand: any
  partnerLogo: any
  currency: string
  vat: number
  firstRegistrationDate: string
  mileage: number
  mileageUnitOfMeasure: string
  previousOwnerCount: any
  yearFirstRegistration: any
  conditionType: string
  subconditionType: string
  category: any
  warrantyDuration: any
  warrantyDurationUnitOfMeasure: any
}

export interface I18Nitem {
  type: string
  car: Car
  bike: any
  locale: string
  services: any[]
  legalNotice: string
  description: string
  title: string
  conditionNote: any
  financialInfo: any
}

export interface Car {
  multimediaFunctionality: any
  images: Image[]
  otherImages: OtherImage[]
  vehicleSKU: VehicleSku
  acceleration: number
  accelerationUnitOfMeasure: string
  bodyStyle: string
  brand: string
  bulletPoints: string[]
  colorName: string
  colorMap: string
  configuration: string
  cO2Emission: any
  cO2EmissionUnitOfMeasure: string
  driveSystem: string
  engineDisplacement: number
  engineDisplacementUnitOfMeasure: string
  engineType: string
  environmentalDescription: string
  fuelCapacity: number
  fuelCapacityUnitOfMeasure: string
  fuelEconomyCity: number
  fuelEconomyCityUnitOfMeasure: string
  fuelEconomyHighway: number
  fuelEconomyHighwayUnitOfMeasure: string
  fuelEconomyCombined: number
  fuelEconomyCombinedUnitOfMeasure: string
  fuelType: string
  genericKeywords: string[]
  includedFeature: string
  indications: any
  insuranceGroup: string
  interiorColor: string
  interiorColorName: string
  itemDimensionsUnitOfMeasure: string
  itemWeightUnitOfMeasure: string
  itemHeight: number
  itemLength: number
  itemWidth: number
  itemWeight: number
  maximumCompatibleNumberSeats: number
  maximumHorsepower: number
  maximumHorsepowerUnitOfMeasure: string
  maximumOperatingDistance: number
  maximumOutputPower: string
  maximumSpeed: number
  maximumSpeedUnitOfMeasure: string
  model: string
  modelName: string
  modelYearRange: string
  numberOfDoors: number
  paymentSchedule: string
  seatMaterial: string
  specialFeatures: any
  storageVolume: number
  storageVolumeUnitOfMeasure: string
  tireType: string
  transmissionType: string
  wheels: string
  wheelMaterial: string
  wheelBase: any
  wheelBaseUnitOfMeasure: any
  year: number
  partNumber: any
  productTaxCode: any
  euEnergyLabelEfficiencyClass: string
  customAttributes: CustomAttribute[]
  options: Option[]
  cylinderCount: any
  torqueValue: any
  torqueUnit: any
  maxTorqueRpm: any
  gearCount: any
  grossCombinationMass: any
  grossVehicleMass: any
  serviceHistory: any
  batteryInformation: any
  conditionMaintenanceInfo: any
  taxHorsepower: any
  taxHorsepowerUnitOfMeasure: any
}

export interface Image {
  id: string
  urlStorage: string
  date: string
  statusImage: string
  countrySource: string
  index: any
  countryImageId: string
  description: string
  view: string
  urlCountry: string
  tags: any[]
}

export interface OtherImage {
  id: string
  urlStorage: string
  date: string
  statusImage: string
  countrySource: string
  index: any
  countryImageId: string
  description: string
  view: string
  urlCountry: string
  tags: any[]
}

export interface VehicleSku {
  vehicleId: string
  vin: string
  plateNumber: any
}

export interface CustomAttribute {
  key: string
  value: string
}

export interface Option {
  category: string
  isAffectingPrice: boolean
  isStandardEquipment: boolean
  name: string
  parentUniqueId: any
  uniqueId: string
}

export interface SalePrice {
  pricingId: string
  price: number
  priceExcludingTaxes: any
}


Por otra parte ya tenía en un fichero esta estructura (Root equivaldría a CampaignDetail):

import { PricingType } from "../enums/pricingType"
import { FormStatus } from "../images-modification/ImagesModificationEntity"

export class CampaignBase {
  constructor(
    public campaignId: string,
    public launchDate: string,
    public dueDate: string,
    public draft: boolean,
    public location: string,
    public partnerBrand: string | undefined,
    public partnerLogo: string | undefined,
    public currency: string,
    public vat: number,
    public firstRegistrationDate: string | undefined,
    public mileage: number,
    public mileageUnitOfMeasure: string,
    public previousOwnerCount: number | undefined,
    public yearFirstRegistration: string | undefined,
    public conditionType: string,
    public subconditionType: string,
    public category: string | undefined)
    {

    } 
}
export class CampaignDetail extends CampaignBase {
  id: string | undefined
  campaignStatus: string | undefined
  campaignGroupId: string | undefined
  campaignParentId: string | undefined
  creationDate: string | undefined
  publicationDate: any | undefined
  modificationDate: string | undefined
  errorDetail: any | undefined
  campaignMarketplaces: CampaignMarketplaceDetail[] | undefined
  sold: boolean | undefined
  i18NItems: I18NitemDetail[] | undefined
  asin: any | undefined
  countrySource: string | undefined
  actualStock: number | undefined
  actualCountryStock: number | undefined
  marketplaceId: string | undefined
  secondaryMarketplaces: string[] | undefined
  pricings: PricingDetail[] | undefined
  salePrices: SalePriceDetail[] | undefined
  loanPrices: LoanDetail[] | undefined
  initialStock: number | undefined
  defaultPricingId: string | undefined
  warrantyDuration: any | undefined
  warrantyDurationUnitOfMeasure: any | undefined
}

export class CampaignMarketplaceDetail {
  marketplaceId: string | undefined
  status: string | undefined
  publicationDate: any | undefined
  cancelDate: any | undefined
  errorDetail: string | undefined
  externalId: any | undefined
  pricings: PricingDetail[] | undefined
  salePrices: SalePriceDetail[] | undefined
  loanPrices: LoanDetail[] | undefined
  images: ImageDetail[] | undefined;
  availableFinanceModes: string[] | undefined;
  metadata: CustomAttributeDetail[] | undefined;
}
export class CampaignMarketplaceModify {
  pricings: PricingDetail[] | undefined
  salePrices: SalePriceDetail[] | undefined
  loanPrices: LoanDetail[] | undefined
  images: ImageDetail[] | undefined;
  availableFinanceModes: string[] | undefined
}

export class MetadataModification {
  metadataProperties: CustomAttributeDetail[] | undefined
}

export class I18NitemBase{
  financialInfo: any | undefined;
  bike: any | undefined;
  constructor(
    public type: string,      
    public locale: string,
    public services: string[] | undefined,
    public legalNotice: string  | undefined,
    public description: string,
    public title: string,
    public conditionNote: string | undefined
    )
    {

    }
}
export class I18NitemDetail extends I18NitemBase {
  car: CarDetail | undefined
  
  
}
export class CarBase {
  constructor(
    public multimediaFunctionality: string | undefined,
    public vehicleSKU: VehicleSkuDetail | undefined,
    public acceleration: number | undefined,
    public accelerationUnitOfMeasure: string | undefined,
    public bodyStyle: string,
    public brand: string,    
    public colorName: string,
    public colorMap: string,
    public configuration: string,
    public cO2Emission: number,
    public cO2EmissionUnitOfMeasure: string,
    public driveSystem: string,
    public engineDisplacement: number,
    public engineDisplacementUnitOfMeasure: string,
    public engineType: string,
    public environmentalDescription: string,
    public fuelCapacity: number,
    public fuelCapacityUnitOfMeasure: string,
    public fuelEconomyCity: number,
    public fuelEconomyCityUnitOfMeasure: string,
    public fuelEconomyHighway: number,
    public fuelEconomyHighwayUnitOfMeasure: string,
    public fuelEconomyCombined: number,
    public fuelEconomyCombinedUnitOfMeasure: string,
    public fuelType: string,    
    public insuranceGroup: string,
    public interiorColor: string,
    public interiorColorName: string,
    public itemDimensionsUnitOfMeasure: string,
    public itemWeightUnitOfMeasure: string,
    public itemHeight: number,
    public itemLength: number,
    public itemWidth: number,
    public itemWeight: number,
    public maximumCompatibleNumberSeats: number,
    public maximumHorsepower: number,
    public maximumHorsepowerUnitOfMeasure: string,   
    public maximumOutputPower: string,
    public maximumSpeed: number,
    public maximumSpeedUnitOfMeasure: string,
    public model: string,
    public modelName: string,
    public modelYearRange: string,
    public numberOfDoors: number,
    public seatMaterial: string,    
    public tireType: string,
    public transmissionType: string,
    public wheels: string,
    public wheelBase: number | undefined,
    public bulletPoints: string[] | undefined,
    public genericKeywords: string[] | undefined,
    public includedFeature: string | undefined,
    public indications: string | undefined,
    public maximumOperatingDistance: number | undefined,
    public paymentSchedule: string | undefined,    
    public specialFeatures: string | undefined,
    public storageVolume: number | undefined,
    public storageVolumeUnitOfMeasure: string | undefined,
    public wheelMaterial: string | undefined,
    public wheelBaseUnitOfMeasure: string | undefined,
    public year: number,   
    public euEnergyLabelEfficiencyClass: string,
    public customAttributes: CustomAttributeDetail[],
    public options: OptionDetail[] | undefined,
    public cylinderCount: number | undefined,   
    public gearCount: number | undefined,
    public grossCombinationMass: string | undefined,
    public grossVehicleMass: string | undefined,
    public serviceHistory: string | undefined,    
    public conditionMaintenanceInfo: ConditionMaintenanceInfoDetail | undefined,
    public partNumber: string | undefined,
    public productTaxCode: string | undefined,
    public torqueValue: string | undefined,
    public torqueUnit: string | undefined,
    public maxTorqueRpm: string | undefined)
    {
 
    }
}
export class CarDetail extends CarBase {
  images: ImageDetail[] | undefined
  otherImages: ImageDetail[] | undefined
}

export class ImageDetail {
  constructor(
  public id: string | undefined,
  public urlStorage: string | undefined,
  public date: string | undefined,
  public statusImage: string | undefined,
  public countrySource: string | undefined,
  public countryImageId: string | undefined,
  public description: any | undefined,
  public view: string | undefined,
  public urlCountry: string | undefined,
  public tags: any[] | undefined) {}
}

export class VehicleSkuDetail {
  constructor(
  public vehicleId: string | undefined,
  public vin: string | undefined,
  public plateNumber: string | undefined)
  {

  }
}

export class CustomAttributeDetail {
  key: string | undefined
  value: string | undefined
}

export class OptionDetail {
  category: string | undefined
  isAffectingPrice: boolean | undefined
  isStandardEquipment: boolean | undefined
  name: string | undefined
  parentUniqueId: string | undefined
  uniqueId: string | undefined
}

export class ConditionMaintenanceInfoDetail {
  constructor(
    public maintenanceInfo: MaintenanceInfoDetail[])
  {
    maintenanceInfo = [];
  }
}
export class MaintenanceInfoForm {
  constructor(
    public dateIn: string,
    public dateOut: string,
    public supplier: string | undefined,
    public operationList: string[],
    public mileage: MileageMaintenanceInfoForm,
    ) {}
}
export class MileageMaintenanceInfoForm{
  constructor(
    public unit: string,
    public value: number
    ) {}
}
export class MaintenanceInfoDetail {
  constructor(
  public dateIn: string,
  public dateOut: string,
  public supplier: string | undefined,
  public operationList: string[],
  public mileage: number,
  public mileageUnitOfMeasure: string
  ) {}
}

export class PricingDetail {
  annualMileageUnit: string | undefined
  yearKms: number | undefined
  termInMonths: number | undefined
  monthFee: number | undefined
  monthFeeExcludingTaxes: any | undefined
  debitInterest: string | undefined
  effectiveInterest: string | undefined
  totalAmountToBePaid: string | undefined
  excessMileageRate: string | undefined
  underMileageRate: string | undefined
  serviceRates: any[] | undefined
  pricingId: string | undefined
  downPayment: number | undefined
}
export class LoanDetail {
  debitInterest: string | undefined
  effectiveInterest: string | undefined
  monthFee: number | undefined
  monthFeeExcludingTaxes: any | undefined
  termInMonths: number | undefined
  totalAmountToBePaid: string | undefined
  downPayment: number | undefined
  pricingId: string | undefined
}

export class SalePriceDetail {
  pricingId: string | undefined
  price: number | undefined
  priceExcludingTaxes: any | undefined
}

export interface EditingPricingData {
  index: number;
  data: PricingDetail | undefined;
  type: PricingType
}
export interface FormStatusByType {
  formStatus: FormStatus;
  type: PricingType
}

Necesito saber si me falta algún campo del typescript que me ha generado la herramienta a partir del json que me falte en lo que ya tenía yo.