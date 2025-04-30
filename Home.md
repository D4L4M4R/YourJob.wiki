Cómo puedo refactorizar las funciones mapDataToCampaignEdit, mapDataToCampaignCreation, mapI18NItems, mapI18NItemsCreation, mapCar y mapCarCreation de aquí:

import { Injectable } from "@angular/core";
import { OmegaServiceBase } from "src/app/core/omegaServiceBase.service";
import { CampaignDetail, CarDetail, ConditionMaintenanceInfoDetail, I18NitemDetail, ImageDetail, OptionDetail, VehicleSkuDetail } from "./campaign-detail";
import { I18Nitem, CampaignEdit, Car, CampaignCreation } from "./campaign-edit";
import { CampaignModificationEntity } from "./campaign-modification-entity";
import { MapperCampaignDataService } from "./mapper-campaign-data-service";

@Injectable({
  providedIn: 'root'
})

export class CampaignModificationMapperService extends OmegaServiceBase {

  constructor(private undoService: MapperCampaignDataService) {
    super();
  }
  //Map original data (CampaignDetail) override data from CampaignModificationEntity
  mapDataToCampaignEdit(currentDateToSave: CampaignModificationEntity | undefined, campaignDetail: CampaignDetail): CampaignEdit | undefined {
    let secondaryData = currentDateToSave?.secondaryData;
    let mainData = currentDateToSave?.mainData;
    let i18nitemsObj: I18Nitem[] | undefined = this.mapI18NItems(currentDateToSave, campaignDetail);
    if (i18nitemsObj && mainData && secondaryData) {
      return new CampaignEdit(campaignDetail.countrySource ?? '', campaignDetail.campaignId, campaignDetail.launchDate, campaignDetail.dueDate, campaignDetail.draft,
        mainData.location, i18nitemsObj, secondaryData?.partnerBrand, secondaryData?.partnerLogo, mainData.currency, mainData.vat,
        secondaryData.firstRegistrationDate, secondaryData.mileageValue, secondaryData.mileageUnit, secondaryData.previousOwnerCount, secondaryData.yearFirstRegistration,
        campaignDetail.conditionType, campaignDetail.subconditionType, secondaryData.category);
    }
    return undefined;
  }
  mapDataToCampaignCreation(currentDateToSave: CampaignModificationEntity | undefined, campaignDetail: CampaignDetail): CampaignCreation | undefined {
    let secondaryData = currentDateToSave?.secondaryData;
    let mainData = currentDateToSave?.mainData;
    let i18nitemsObj: I18NitemDetail[] | undefined = this.mapI18NItemsCreation(currentDateToSave, campaignDetail);
    if (i18nitemsObj && mainData && secondaryData) {
      return new CampaignCreation(
        campaignDetail.asin, campaignDetail.actualStock, campaignDetail.actualCountryStock, campaignDetail.marketplaceId, campaignDetail.secondaryMarketplaces,
        currentDateToSave?.leasingPrices, currentDateToSave?.salePrices, currentDateToSave?.loanPrices,
        campaignDetail.initialStock, campaignDetail.defaultPricingId, campaignDetail.warrantyDuration, campaignDetail.warrantyDurationUnitOfMeasure,

        campaignDetail.countrySource ?? '', i18nitemsObj, campaignDetail.campaignId, campaignDetail.launchDate, campaignDetail.dueDate, campaignDetail.draft,
        mainData.location, secondaryData?.partnerBrand, secondaryData?.partnerLogo, mainData.currency, mainData.vat,
        secondaryData.firstRegistrationDate, secondaryData.mileageValue, secondaryData.mileageUnit, secondaryData.previousOwnerCount, secondaryData.yearFirstRegistration,
        campaignDetail.conditionType, campaignDetail.subconditionType, secondaryData.category);
    }
    return undefined;
  }
  private mapI18NItems(currentDateToSave: CampaignModificationEntity | undefined, campaignDetail: CampaignDetail): I18Nitem[] | undefined {
    let secondaryData = currentDateToSave?.secondaryData;
    let mainData = currentDateToSave?.mainData;
    let i18nitemsObj: I18Nitem[] = [];
    let carObj: Car | undefined = this.mapCar(currentDateToSave, campaignDetail);
    if (carObj) {
      if (campaignDetail && campaignDetail.i18NItems && mainData) {
        let i18NItems: I18Nitem = new I18Nitem(campaignDetail.i18NItems[0].type, campaignDetail.i18NItems[0].locale,
          secondaryData?.services, secondaryData?.legalNotice, mainData.description, mainData.title,
          secondaryData?.conditionNote, carObj);
        i18nitemsObj.push(i18NItems);
      }
      return i18nitemsObj;
    }
    return undefined;
  }

  private mapI18NItemsCreation(currentDateToSave: CampaignModificationEntity | undefined, campaignDetail: CampaignDetail): I18NitemDetail[] | undefined {
    let secondaryData = currentDateToSave?.secondaryData;
    let mainData = currentDateToSave?.mainData;
    let i18nitemsObj: I18NitemDetail[] = [];
    let carObj: CarDetail | undefined = this.mapCarCreation(currentDateToSave, campaignDetail);
    if (carObj) {
      if (campaignDetail && campaignDetail.i18NItems && mainData) {
        let i18NItems: I18NitemDetail = new I18NitemDetail(campaignDetail.i18NItems[0].type, campaignDetail.i18NItems[0].locale,
          secondaryData?.services, secondaryData?.legalNotice, mainData.description, mainData.title,
          secondaryData?.conditionNote);

        i18NItems.car = carObj;

        i18nitemsObj.push(i18NItems);
      }
      return i18nitemsObj;
    }
    return undefined;
  }

  private mapCar(currentDateToSave: CampaignModificationEntity | undefined, campaignDetail: CampaignDetail): Car | undefined {
    if (currentDateToSave) {
      let secondaryData = currentDateToSave.secondaryData;
      let insuranceGroup = '';
      let mainData = currentDateToSave.mainData;
      let optionsTabData = currentDateToSave.options;
      let conditionMaintenanceInfoObj: ConditionMaintenanceInfoDetail | undefined = undefined;
      let customAttributesObj: any | undefined = undefined;
      let optionsObj: OptionDetail[] | undefined = undefined;
      if (campaignDetail && campaignDetail.i18NItems && campaignDetail.i18NItems[0].car
        && campaignDetail.i18NItems[0].car.vehicleSKU && secondaryData && mainData && optionsTabData) {
        let vehicleSkuObj: VehicleSkuDetail = { ...campaignDetail.i18NItems[0].car.vehicleSKU };
        let carOriginalValues: Car = campaignDetail.i18NItems[0].car;
        if (optionsTabData.options && optionsTabData.options.length > 0)
          optionsObj = [...optionsTabData.options];
        if (currentDateToSave.customAttributes && currentDateToSave.customAttributes.length > 0)
          customAttributesObj = [...currentDateToSave.customAttributes];
        if (currentDateToSave.maintenanceInformation
          && currentDateToSave.maintenanceInformation.maintenanceInfo
          && currentDateToSave.maintenanceInformation.maintenanceInfo.length > 0)
          conditionMaintenanceInfoObj = new ConditionMaintenanceInfoDetail([...currentDateToSave.maintenanceInformation.maintenanceInfo]);

        let carObj: Car = new Car(
          optionsTabData.multimediaFunctionality,
          vehicleSkuObj,
          mainData?.accelerationValue,
          mainData?.accelerationUnit,
          mainData.bodyStyle, mainData.brand,
          mainData.colorName, mainData.colorMap, mainData.configuration, mainData.cO2EmissionValue, mainData.cO2EmissionUnit, mainData.driveSystem, mainData.engineDisplacementValue,
          mainData.engineDisplacementUnit, mainData.engineType, mainData.environmentalDescription, mainData.fuelCapacityValue, mainData.fuelCapacityUnit,
          mainData.fuelEconomyCityValue, mainData.fuelEconomyCityUnit, mainData.fuelEconomyHighwayValue, mainData.fuelEconomyHighwayUnit, mainData.fuelEconomyCombinedValue,
          mainData.fuelEconomyCombinedUnit, mainData.fuelType, mainData.insuranceGroup, mainData.interiorColor, mainData.interiorColorName,
          mainData.itemDimensions, mainData.itemWeightUnit, mainData.itemHeight, mainData.itemLength, mainData.itemWidth, mainData.itemWeightValue,
          mainData.maximumCompatibleNumberSeats, mainData.maximumHorsepowerValue, mainData.maximumHorsepowerUnit, mainData.maximumOutputPower, mainData.maximumSpeedValue,
          mainData.maximumSpeedUnit, mainData.model, mainData.modelName, mainData.modelYearRange, mainData.numberOfDoors, mainData.seatMaterial, secondaryData.tireType,
          mainData.transmissionType, secondaryData.wheels, secondaryData.wheelBase,
          secondaryData?.bulletPoints, secondaryData?.genericKeyWords, optionsTabData.includedFeature, secondaryData?.indications, secondaryData?.maximumOperatingDistance,
          secondaryData?.paymentSchedule, optionsTabData.specialFeatures, secondaryData?.storageVolumeValue, secondaryData?.storageVolumeUnit, secondaryData.wheelMaterial,
          secondaryData.wheelBaseUnitOfMeasure, mainData.year, mainData.euEnergyLabelEfficiencyClass,
          customAttributesObj, optionsObj,
          secondaryData?.cylinderCount, secondaryData?.gearCount, secondaryData?.grossCombinationMass, secondaryData?.grossVehicleMass, secondaryData?.serviceHistory,
          conditionMaintenanceInfoObj,
          carOriginalValues.partNumber, carOriginalValues.productTaxCode, carOriginalValues.torqueValue, carOriginalValues.torqueUnit, carOriginalValues.maxTorqueRpm);
        return carObj;
      }
    }
    return undefined;
  }

  private mapCarCreation(currentDateToSave: CampaignModificationEntity | undefined, campaignDetail: CampaignDetail): CarDetail | undefined {
    if (currentDateToSave) {
      let secondaryData = currentDateToSave.secondaryData;
      let mainData = currentDateToSave.mainData;
      let optionsTabData = currentDateToSave.options;
      let conditionMaintenanceInfoObj: ConditionMaintenanceInfoDetail | undefined = undefined;
      let customAttributesObj: any | undefined = undefined;
      let optionsObj: OptionDetail[] | undefined = undefined;
      if (campaignDetail && campaignDetail.i18NItems && campaignDetail.i18NItems[0].car
        && campaignDetail.i18NItems[0].car.vehicleSKU && secondaryData && mainData && optionsTabData) {
        let vehicleSkuObj: VehicleSkuDetail = { ...campaignDetail.i18NItems[0].car.vehicleSKU };
        let carOriginalValues: Car = campaignDetail.i18NItems[0].car;
        if (optionsTabData.options && optionsTabData.options.length > 0)
          optionsObj = [...optionsTabData.options];
        if (currentDateToSave.customAttributes && currentDateToSave.customAttributes.length > 0)
          customAttributesObj = [...currentDateToSave.customAttributes];
        if (currentDateToSave.maintenanceInformation
          && currentDateToSave.maintenanceInformation.maintenanceInfo
          && currentDateToSave.maintenanceInformation.maintenanceInfo.length > 0)
          conditionMaintenanceInfoObj = new ConditionMaintenanceInfoDetail([...currentDateToSave.maintenanceInformation.maintenanceInfo]);

        let carObj: CarDetail = new CarDetail(
          optionsTabData.multimediaFunctionality,
          vehicleSkuObj,
          mainData?.accelerationValue,
          mainData?.accelerationUnit,
          mainData.bodyStyle, mainData.brand,
          mainData.colorName, mainData.colorMap, mainData.configuration, mainData.cO2EmissionValue, mainData.cO2EmissionUnit, mainData.driveSystem, mainData.engineDisplacementValue,
          mainData.engineDisplacementUnit, mainData.engineType, mainData.environmentalDescription, mainData.fuelCapacityValue, mainData.fuelCapacityUnit,
          mainData.fuelEconomyCityValue, mainData.fuelEconomyCityUnit, mainData.fuelEconomyHighwayValue, mainData.fuelEconomyHighwayUnit, mainData.fuelEconomyCombinedValue,
          mainData.fuelEconomyCombinedUnit, mainData.fuelType, mainData.insuranceGroup, mainData.interiorColor, mainData.interiorColorName,
          mainData.itemDimensions, mainData.itemWeightUnit, mainData.itemHeight, mainData.itemLength, mainData.itemWidth, mainData.itemWeightValue,
          mainData.maximumCompatibleNumberSeats, mainData.maximumHorsepowerValue, mainData.maximumHorsepowerUnit, mainData.maximumOutputPower, mainData.maximumSpeedValue,
          mainData.maximumSpeedUnit, mainData.model, mainData.modelName, mainData.modelYearRange, mainData.numberOfDoors, mainData.seatMaterial, secondaryData.tireType,
          mainData.transmissionType, secondaryData.wheels, secondaryData.wheelBase,
          secondaryData?.bulletPoints, secondaryData?.genericKeyWords, optionsTabData.includedFeature, secondaryData?.indications, secondaryData?.maximumOperatingDistance,
          secondaryData?.paymentSchedule, optionsTabData.specialFeatures, secondaryData?.storageVolumeValue, secondaryData?.storageVolumeUnit, secondaryData.wheelMaterial,
          secondaryData.wheelBaseUnitOfMeasure, mainData.year, mainData.euEnergyLabelEfficiencyClass,
          customAttributesObj, optionsObj,
          secondaryData?.cylinderCount, secondaryData?.gearCount, secondaryData?.grossCombinationMass, secondaryData?.grossVehicleMass, secondaryData?.serviceHistory,
          conditionMaintenanceInfoObj,
          carOriginalValues.partNumber, carOriginalValues.productTaxCode, carOriginalValues.torqueValue, carOriginalValues.torqueUnit, carOriginalValues.maxTorqueRpm);

        let allImages = currentDateToSave?.images ? [...currentDateToSave?.images] : [];

        let mainImage = allImages.shift();
        carObj.images = [];
        carObj.images.push(mainImage!);
        carObj.otherImages = allImages ?? [];

        return carObj;
      }
    }
    return undefined;
  }

  mapCampaignDetailToCampaignModificationEntity(campaignDetail: CampaignDetail): CampaignModificationEntity {
    let data = new CampaignModificationEntity();
    let images: ImageDetail[] = [];
    if (campaignDetail && campaignDetail.i18NItems && campaignDetail.i18NItems.length > 0 && campaignDetail.i18NItems[0].car) {
      let carData = campaignDetail.i18NItems[0].car;
      if (carData.customAttributes) {
        data.customAttributes = [...carData.customAttributes];
      }
      if (carData?.images) {
        carData.images.forEach(i => {
          images.push(i);
        })
      };
      if (carData?.otherImages) {
        carData.otherImages.forEach(i => {
          images.push(i);
        })
      };
      //Initial information from the campaign
      data.images = [...images];
      data.loanPrices = campaignDetail.loanPrices ? [...campaignDetail.loanPrices] : undefined;
      data.leasingPrices = campaignDetail.pricings ? [...campaignDetail.pricings] : undefined;
      data.salePrices = campaignDetail.salePrices ? [...campaignDetail.salePrices] : undefined;


      this.undoService.mapSecondaryInformation(campaignDetail, carData, data);
      this.undoService.mapMainDataInformation(campaignDetail, campaignDetail.i18NItems[0], data);
      this.undoService.mapOptionsTabInformation(campaignDetail, carData, data);
      if (campaignDetail.i18NItems[0].car.conditionMaintenanceInfo)
        this.undoService.mapMaintenanceInformation(campaignDetail.i18NItems[0].car.conditionMaintenanceInfo.maintenanceInfo, data);
    }
    return data;
  }
  mapCampaignModificationEntityToCampaignDetail(campaignModificationEntity: CampaignModificationEntity, campaignDetail: CampaignDetail) {
    if (campaignDetail?.i18NItems && campaignDetail?.i18NItems?.length > 0 && campaignDetail!.i18NItems[0]!.car) {
      campaignDetail!.i18NItems[0].car.images = campaignModificationEntity.images?.slice(0, 1);
      campaignDetail!.i18NItems[0].car.otherImages = campaignModificationEntity.images?.slice(1);
      campaignDetail.pricings = [...campaignModificationEntity.leasingPrices ?? []];
      campaignDetail.loanPrices = [...campaignModificationEntity.loanPrices ?? []];
      campaignDetail.salePrices = [...campaignModificationEntity.salePrices ?? []];
    }




    if (campaignDetail && campaignDetail.i18NItems && campaignDetail.i18NItems.length > 0 && campaignDetail.i18NItems[0].car) {
      let c = campaignDetail;
      let i18NitemDetail = campaignDetail.i18NItems[0];
      let car = i18NitemDetail.car;
      if (car && campaignModificationEntity.mainData && campaignModificationEntity.secondaryData && campaignModificationEntity.options) {
        car.options = [...campaignModificationEntity.options.options ?? []];
        car.multimediaFunctionality = campaignModificationEntity.options.multimediaFunctionality;
        car.includedFeature = campaignModificationEntity.options.includedFeature;
        car.specialFeatures = campaignModificationEntity.options.specialFeatures;
        car.conditionMaintenanceInfo = campaignModificationEntity.maintenanceInformation;
        car.storageVolumeUnitOfMeasure = campaignModificationEntity.secondaryData.storageVolumeUnit;
        car.storageVolume = campaignModificationEntity.secondaryData.storageVolumeValue;
        car.genericKeywords = campaignModificationEntity.secondaryData.genericKeyWords;
        car.indications = campaignModificationEntity.secondaryData.indications;
        car.maximumOperatingDistance = campaignModificationEntity.secondaryData.maximumOperatingDistance;
        car.paymentSchedule = campaignModificationEntity.secondaryData.paymentSchedule;
        car.wheelMaterial = campaignModificationEntity.secondaryData.wheelMaterial;
        car.wheelBaseUnitOfMeasure = campaignModificationEntity.secondaryData.wheelBaseUnitOfMeasure;
        car.cylinderCount = campaignModificationEntity.secondaryData.cylinderCount;
        car.gearCount = campaignModificationEntity.secondaryData.gearCount;
        car.grossCombinationMass = campaignModificationEntity.secondaryData.grossCombinationMass;
        car.grossVehicleMass = campaignModificationEntity.secondaryData.grossVehicleMass;
        car.serviceHistory = campaignModificationEntity.secondaryData.serviceHistory;
        i18NitemDetail.services = campaignModificationEntity.secondaryData.services;
        i18NitemDetail.legalNotice = campaignModificationEntity.secondaryData.legalNotice;
        i18NitemDetail.conditionNote = campaignModificationEntity.secondaryData.conditionNote;
        c.firstRegistrationDate = campaignModificationEntity.secondaryData.firstRegistrationDate;
        c.previousOwnerCount = campaignModificationEntity.secondaryData.previousOwnerCount;
        c.partnerBrand = campaignModificationEntity.secondaryData.partnerBrand;
        c.partnerLogo = campaignModificationEntity.secondaryData.partnerLogo;
        c.category = campaignModificationEntity.secondaryData.category;
        car.tireType = campaignModificationEntity.secondaryData.tireType;
        car.wheels = campaignModificationEntity.secondaryData.wheels;
        c.mileageUnitOfMeasure = campaignModificationEntity.secondaryData.mileageUnit;
        c.mileage = campaignModificationEntity.secondaryData.mileageValue;
        car.wheelBase = campaignModificationEntity.secondaryData.wheelBase;
        c.yearFirstRegistration = campaignModificationEntity.secondaryData.yearFirstRegistration;
        i18NitemDetail.description = campaignModificationEntity.mainData.description;
        i18NitemDetail.title = campaignModificationEntity.mainData.title;
        c.currency = campaignModificationEntity.mainData.currency;
        c.vat = campaignModificationEntity.mainData.vat;
        c.location = campaignModificationEntity.mainData.location;
        car.brand = campaignModificationEntity.mainData.brand;
        car.year = campaignModificationEntity.mainData.year;
        car.modelName = campaignModificationEntity.mainData.modelName;
        car.bodyStyle = campaignModificationEntity.mainData.bodyStyle;
        car.driveSystem = campaignModificationEntity.mainData.driveSystem;
        car.engineDisplacementUnitOfMeasure = campaignModificationEntity.mainData.engineDisplacementUnit;
        car.engineDisplacement = campaignModificationEntity.mainData.engineDisplacementValue;
        car.fuelType = campaignModificationEntity.mainData.fuelType;
        car.maximumHorsepowerUnitOfMeasure = campaignModificationEntity.mainData.maximumHorsepowerUnit;
        car.maximumHorsepower = campaignModificationEntity.mainData.maximumHorsepowerValue;
        car.maximumOutputPower = campaignModificationEntity.mainData.maximumOutputPower;
        car.modelYearRange = campaignModificationEntity.mainData.modelYearRange;
        car.transmissionType = campaignModificationEntity.mainData.transmissionType;
        car.model = campaignModificationEntity.mainData.model;
        car.configuration = campaignModificationEntity.mainData.configuration;
        car.colorMap = campaignModificationEntity.mainData.colorMap;
        car.interiorColor = campaignModificationEntity.mainData.interiorColor;
        car.colorName = campaignModificationEntity.mainData.colorName;
        car.interiorColorName = campaignModificationEntity.mainData.interiorColorName;
        car.engineType = campaignModificationEntity.mainData.engineType;
        car.cO2EmissionUnitOfMeasure = campaignModificationEntity.mainData.cO2EmissionUnit;
        car.cO2Emission = campaignModificationEntity.mainData.cO2EmissionValue;
        car.maximumSpeedUnitOfMeasure = campaignModificationEntity.mainData.maximumSpeedUnit;
        car.maximumSpeed = campaignModificationEntity.mainData.maximumSpeedValue;
        car.environmentalDescription = campaignModificationEntity.mainData.environmentalDescription;
        car.euEnergyLabelEfficiencyClass = campaignModificationEntity.mainData.euEnergyLabelEfficiencyClass;
        car.fuelCapacityUnitOfMeasure = campaignModificationEntity.mainData.fuelCapacityUnit;
        car.fuelCapacity = campaignModificationEntity.mainData.fuelCapacityValue;
        car.fuelEconomyCityUnitOfMeasure = campaignModificationEntity.mainData.fuelEconomyCityUnit;
        car.fuelEconomyCity = campaignModificationEntity.mainData.fuelEconomyCityValue;
        car.fuelEconomyHighwayUnitOfMeasure = campaignModificationEntity.mainData.fuelEconomyHighwayUnit;
        car.fuelEconomyHighway = campaignModificationEntity.mainData.fuelEconomyHighwayValue;
        car.fuelEconomyCombinedUnitOfMeasure = campaignModificationEntity.mainData.fuelEconomyCombinedUnit;
        car.fuelEconomyCombined = campaignModificationEntity.mainData.fuelEconomyCombinedValue;
        car.itemDimensionsUnitOfMeasure = campaignModificationEntity.mainData.itemDimensions;
        car.itemHeight = campaignModificationEntity.mainData.itemHeight;
        car.itemLength = campaignModificationEntity.mainData.itemLength;
        car.itemWidth = campaignModificationEntity.mainData.itemWidth;
        car.itemWeightUnitOfMeasure = campaignModificationEntity.mainData.itemWeightUnit;
        car.itemWeight = campaignModificationEntity.mainData.itemWeightValue;
        car.insuranceGroup = campaignModificationEntity.mainData.insuranceGroup;
        car.maximumCompatibleNumberSeats = campaignModificationEntity.mainData.maximumCompatibleNumberSeats;
        car.numberOfDoors = campaignModificationEntity.mainData.numberOfDoors;
        car.seatMaterial = campaignModificationEntity.mainData.seatMaterial;
        car.accelerationUnitOfMeasure = campaignModificationEntity.mainData.accelerationUnit;
        car.acceleration = campaignModificationEntity.mainData.accelerationValue;
      }
    }
  }
}



Teniendo en cuenta que:

import { PricingType } from "../enums/pricingType"
import { FormStatus } from "../images-modification/ImagesModificationEntity"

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
    public category: string | undefined) {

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

export class I18NitemBase {
  financialInfo: any | undefined;
  bike: any | undefined;
  constructor(
    public type: string,
    public locale: string,
    public services: string[] | undefined,
    public legalNotice: string | undefined,
    public description: string,
    public title: string,
    public conditionNote: string | undefined
  ) {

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
    public maxTorqueRpm: string | undefined) {

  }
}
export class CarDetail extends CarBase {

  public images: ImageDetail[] | undefined;
  public otherImages: ImageDetail[] | undefined;

  constructor(
    multimediaFunctionality: string | undefined,
    vehicleSKU: VehicleSkuDetail | undefined,
    acceleration: number | undefined,
    accelerationUnitOfMeasure: string | undefined,
    bodyStyle: string,
    brand: string,
    colorName: string,
    colorMap: string,
    configuration: string,
    cO2Emission: number,
    cO2EmissionUnitOfMeasure: string,
    driveSystem: string,
    engineDisplacement: number,
    engineDisplacementUnitOfMeasure: string,
    engineType: string,
    environmentalDescription: string,
    fuelCapacity: number,
    fuelCapacityUnitOfMeasure: string,
    fuelEconomyCity: number,
    fuelEconomyCityUnitOfMeasure: string,
    fuelEconomyHighway: number,
    fuelEconomyHighwayUnitOfMeasure: string,
    fuelEconomyCombined: number,
    fuelEconomyCombinedUnitOfMeasure: string,
    fuelType: string,
    insuranceGroup: string,
    interiorColor: string,
    interiorColorName: string,
    itemDimensionsUnitOfMeasure: string,
    itemWeightUnitOfMeasure: string,
    itemHeight: number,
    itemLength: number,
    itemWidth: number,
    itemWeight: number,
    maximumCompatibleNumberSeats: number,
    maximumHorsepower: number,
    maximumHorsepowerUnitOfMeasure: string,
    maximumOutputPower: string,
    maximumSpeed: number,
    maximumSpeedUnitOfMeasure: string,
    model: string,
    modelName: string,
    modelYearRange: string,
    numberOfDoors: number,
    seatMaterial: string,
    tireType: string,
    transmissionType: string,
    wheels: string,
    wheelBase: number | undefined,
    bulletPoints: string[] | undefined,
    genericKeywords: string[] | undefined,
    includedFeature: string | undefined,
    indications: string | undefined,
    maximumOperatingDistance: number | undefined,
    paymentSchedule: string | undefined,
    specialFeatures: string | undefined,
    storageVolume: number | undefined,
    storageVolumeUnitOfMeasure: string | undefined,
    wheelMaterial: string | undefined,
    wheelBaseUnitOfMeasure: string | undefined,
    year: number,
    euEnergyLabelEfficiencyClass: string,
    customAttributes: CustomAttributeDetail[],
    options: OptionDetail[] | undefined,
    cylinderCount: number | undefined,
    gearCount: number | undefined,
    grossCombinationMass: string | undefined,
    grossVehicleMass: string | undefined,
    serviceHistory: string | undefined,
    conditionMaintenanceInfo: ConditionMaintenanceInfoDetail | undefined,
    partNumber: string | undefined,
    productTaxCode: string | undefined,
    torqueValue: string | undefined,
    torqueUnit: string | undefined,
    maxTorqueRpm: string | undefined) {
    super(multimediaFunctionality,
      vehicleSKU,
      acceleration,
      accelerationUnitOfMeasure,
      bodyStyle,
      brand,
      colorName,
      colorMap,
      configuration,
      cO2Emission,
      cO2EmissionUnitOfMeasure,
      driveSystem,
      engineDisplacement,
      engineDisplacementUnitOfMeasure,
      engineType,
      environmentalDescription,
      fuelCapacity,
      fuelCapacityUnitOfMeasure,
      fuelEconomyCity,
      fuelEconomyCityUnitOfMeasure,
      fuelEconomyHighway,
      fuelEconomyHighwayUnitOfMeasure,
      fuelEconomyCombined,
      fuelEconomyCombinedUnitOfMeasure,
      fuelType,
      insuranceGroup,
      interiorColor,
      interiorColorName,
      itemDimensionsUnitOfMeasure,
      itemWeightUnitOfMeasure,
      itemHeight,
      itemLength,
      itemWidth,
      itemWeight,
      maximumCompatibleNumberSeats,
      maximumHorsepower,
      maximumHorsepowerUnitOfMeasure,
      maximumOutputPower,
      maximumSpeed,
      maximumSpeedUnitOfMeasure,
      model,
      modelName,
      modelYearRange,
      numberOfDoors,
      seatMaterial,
      tireType,
      transmissionType,
      wheels,
      wheelBase,
      bulletPoints,
      genericKeywords,
      includedFeature,
      indications,
      maximumOperatingDistance,
      paymentSchedule,
      specialFeatures,
      storageVolume,
      storageVolumeUnitOfMeasure,
      wheelMaterial,
      wheelBaseUnitOfMeasure,
      year,
      euEnergyLabelEfficiencyClass,
      customAttributes,
      options,
      cylinderCount,
      gearCount,
      grossCombinationMass,
      grossVehicleMass,
      serviceHistory,
      conditionMaintenanceInfo,
      partNumber,
      productTaxCode,
      torqueValue,
      torqueUnit,
      maxTorqueRpm)
  }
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
    public tags: any[] | undefined) { }
}

export class VehicleSkuDetail {
  constructor(
    public vehicleId: string | undefined,
    public vin: string | undefined,
    public plateNumber: string | undefined) {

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
    public maintenanceInfo: MaintenanceInfoDetail[]) {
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
  ) { }
}
export class MileageMaintenanceInfoForm {
  constructor(
    public unit: string,
    public value: number
  ) { }
}
export class MaintenanceInfoDetail {
  constructor(
    public dateIn: string,
    public dateOut: string,
    public supplier: string | undefined,
    public operationList: string[],
    public mileage: number,
    public mileageUnitOfMeasure: string
  ) { }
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