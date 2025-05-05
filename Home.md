En la función createCarBase, en la línea
const vehicleSkuObj: VehicleSkuDetail = { ...carOriginal.vehicleSKU };
Me subraya vehicleSkuObj y me da este error:

Type '{ vehicleId?: string | undefined; vin?: string | undefined; plateNumber?: string | undefined; }' is not assignable to type 'VehicleSkuDetail'.
  Property 'vehicleId' is optional in type '{ vehicleId?: string | undefined; vin?: string | undefined; plateNumber?: string | undefined; }' but required in type 'VehicleSkuDetail'.ts(2322)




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

  mapDataToCampaignEdit(entity: CampaignModificationEntity | undefined, campaignDetail: CampaignDetail): CampaignEdit | undefined {
    const main = entity?.mainData;
    const secondary = entity?.secondaryData;
    const i18nItems = this.mapI18NItems(entity, campaignDetail);
    if (main && secondary && i18nItems) {
      return new CampaignEdit(
        campaignDetail.countrySource ?? '',
        campaignDetail.campaignId,
        campaignDetail.launchDate,
        campaignDetail.dueDate,
        campaignDetail.draft,
        main.location,
        i18nItems,
        secondary.partnerBrand,
        secondary.partnerLogo,
        main.currency,
        main.vat,
        secondary.firstRegistrationDate,
        secondary.mileageValue,
        secondary.mileageUnit,
        secondary.previousOwnerCount,
        secondary.yearFirstRegistration,
        campaignDetail.conditionType,
        campaignDetail.subconditionType,
        secondary.category
      );
    }
    return undefined;
  }

  mapDataToCampaignCreation(entity: CampaignModificationEntity | undefined, campaignDetail: CampaignDetail): CampaignCreation | undefined {
    const main = entity?.mainData;
    const secondary = entity?.secondaryData;
    const i18nItems = this.mapI18NItemsCreation(entity, campaignDetail);
    if (main && secondary && i18nItems) {
      return new CampaignCreation(
        campaignDetail.asin,
        campaignDetail.actualStock,
        campaignDetail.actualCountryStock,
        campaignDetail.marketplaceId,
        campaignDetail.secondaryMarketplaces,
        entity?.leasingPrices,
        entity?.salePrices,
        entity?.loanPrices,
        campaignDetail.initialStock,
        campaignDetail.defaultPricingId,
        campaignDetail.warrantyDuration,
        campaignDetail.warrantyDurationUnitOfMeasure,
        campaignDetail.countrySource ?? '',
        i18nItems,
        campaignDetail.campaignId,
        campaignDetail.launchDate,
        campaignDetail.dueDate,
        campaignDetail.draft,
        main.location,
        secondary.partnerBrand,
        secondary.partnerLogo,
        main.currency,
        main.vat,
        secondary.firstRegistrationDate,
        secondary.mileageValue,
        secondary.mileageUnit,
        secondary.previousOwnerCount,
        secondary.yearFirstRegistration,
        campaignDetail.conditionType,
        campaignDetail.subconditionType,
        secondary.category
      );
    }
    return undefined;
  }

  private mapI18NItems(entity: CampaignModificationEntity | undefined, campaignDetail: CampaignDetail): I18Nitem[] | undefined {
    const car = this.mapCar(entity, campaignDetail);
    return this.mapI18NItemsBase(I18Nitem, car, campaignDetail, entity);
  }

  private mapI18NItemsCreation(entity: CampaignModificationEntity | undefined, campaignDetail: CampaignDetail): I18NitemDetail[] | undefined {
    const car = this.mapCarCreation(entity, campaignDetail);
    return this.mapI18NItemsBase(I18NitemDetail, car, campaignDetail, entity);
  }

  private mapI18NItemsBase<T extends I18Nitem | I18NitemDetail>(
    i18nClass: new (...args: any[]) => T,
    car: Car | CarDetail | undefined,
    campaignDetail: CampaignDetail,
    entity: CampaignModificationEntity | undefined
  ): T[] | undefined {
    const secondary = entity?.secondaryData;
    const main = entity?.mainData;
    if (car && campaignDetail?.i18NItems?.length && main) {
      const base = campaignDetail.i18NItems[0];
      const item = new i18nClass(
        base.type,
        base.locale,
        secondary?.services,
        secondary?.legalNotice,
        main.description,
        main.title,
        secondary?.conditionNote
      );
      if ('car' in item) (item as I18NitemDetail).car = car as CarDetail;
      else (item as I18Nitem).car = car as Car;
      return [item];
    }
    return undefined;
  }

  private createCarBase<T extends Car | CarDetail>(
    carClass: new (...args: any[]) => T,
    entity: CampaignModificationEntity,
    campaignDetail: CampaignDetail
  ): T | undefined {
    const secondary = entity.secondaryData;
    const main = entity.mainData;
    const optionsTab = entity.options;

    if (
      campaignDetail?.i18NItems?.[0]?.car &&
      campaignDetail.i18NItems[0].car.vehicleSKU &&
      secondary && main && optionsTab
    ) {
      const carOriginal = campaignDetail.i18NItems[0].car;
      const vehicleSkuObj: VehicleSkuDetail = { ...carOriginal.vehicleSKU };
      const customAttributes = entity.customAttributes ?? [];
      const options = optionsTab.options ?? [];
      const maintenance = entity.maintenanceInformation?.maintenanceInfo ?? [];
      const conditionMaintenanceInfo = maintenance.length > 0 ? new ConditionMaintenanceInfoDetail([...maintenance]) : undefined;

      const args = [
        optionsTab.multimediaFunctionality, vehicleSkuObj, main.accelerationValue, main.accelerationUnit, main.bodyStyle,
        main.brand, main.colorName, main.colorMap, main.configuration, main.cO2EmissionValue, main.cO2EmissionUnit,
        main.driveSystem, main.engineDisplacementValue, main.engineDisplacementUnit, main.engineType,
        main.environmentalDescription, main.fuelCapacityValue, main.fuelCapacityUnit, main.fuelEconomyCityValue,
        main.fuelEconomyCityUnit, main.fuelEconomyHighwayValue, main.fuelEconomyHighwayUnit, main.fuelEconomyCombinedValue,
        main.fuelEconomyCombinedUnit, main.fuelType, main.insuranceGroup, main.interiorColor, main.interiorColorName,
        main.itemDimensions, main.itemWeightUnit, main.itemHeight, main.itemLength, main.itemWidth, main.itemWeightValue,
        main.maximumCompatibleNumberSeats, main.maximumHorsepowerValue, main.maximumHorsepowerUnit, main.maximumOutputPower,
        main.maximumSpeedValue, main.maximumSpeedUnit, main.model, main.modelName, main.modelYearRange, main.numberOfDoors,
        main.seatMaterial, secondary.tireType, main.transmissionType, secondary.wheels, secondary.wheelBase,
        secondary.bulletPoints, secondary.genericKeyWords, optionsTab.includedFeature, secondary.indications,
        secondary.maximumOperatingDistance, secondary.paymentSchedule, optionsTab.specialFeatures,
        secondary.storageVolumeValue, secondary.storageVolumeUnit, secondary.wheelMaterial, secondary.wheelBaseUnitOfMeasure,
        main.year, main.euEnergyLabelEfficiencyClass, [...customAttributes], [...options],
        secondary.cylinderCount, secondary.gearCount, secondary.grossCombinationMass, secondary.grossVehicleMass,
        secondary.serviceHistory, conditionMaintenanceInfo, carOriginal.partNumber, carOriginal.productTaxCode,
        carOriginal.torqueValue, carOriginal.torqueUnit, carOriginal.maxTorqueRpm
      ];

      const car = new carClass(...args);

      if (car instanceof CarDetail) {
        const images = [...(entity.images ?? [])];
        car.images = images.length ? [images[0]] : [];
        car.otherImages = images.slice(1);
      }

      return car;
    }
    return undefined;
  }

  private mapCar(entity: CampaignModificationEntity | undefined, campaignDetail: CampaignDetail): Car | undefined {
    return entity ? this.createCarBase(Car, entity, campaignDetail) : undefined;
  }

  private mapCarCreation(entity: CampaignModificationEntity | undefined, campaignDetail: CampaignDetail): CarDetail | undefined {
    return entity ? this.createCarBase(CarDetail, entity, campaignDetail) : undefined;
  }
}
