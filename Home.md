Necesito saber si en la clase CampaignEdit me falta algun campo del typescript que me ha generado la herramienta a partir del json:

import { CampaignBase, CarBase, ConditionMaintenanceInfoDetail, CustomAttributeDetail, I18NitemBase, OptionDetail, VehicleSkuDetail } from "./campaign-detail";

export class CampaignEdit extends CampaignBase {
  constructor(
    public countrySource:string,
    campaignId: string,
    launchDate: string,
    dueDate: string,
    draft: boolean,
    location: string,
    public i18NItems: I18Nitem[],
    partnerBrand: string | undefined,
    partnerLogo: string | undefined,
    currency: string,
    vat: number,
    firstRegistrationDate: string | undefined,
    mileage: number,
    mileageUnitOfMeasure: string,
    previousOwnerCount: number | undefined,
    yearFirstRegistration: string | undefined,
    conditionType: string,
    subconditionType: string,
    category: string | undefined)
    {
        super(campaignId,launchDate,dueDate,draft,location,partnerBrand,partnerLogo,
          currency,vat,firstRegistrationDate,mileage,mileageUnitOfMeasure,previousOwnerCount,
          yearFirstRegistration,conditionType,subconditionType,category);
    }
  }
  
  export class I18Nitem extends I18NitemBase {
    constructor(
      type:string,
      locale:string,
      services:string[] | undefined,
      legalNotice:string | undefined,
      description:string,
      title:string,
      conditionNote:string | undefined,
      public car: Car){
        super(type,locale,services,legalNotice,description,title,conditionNote)
      }
  }
  
  export class Car extends CarBase {   
  }  
  
  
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