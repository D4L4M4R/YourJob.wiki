Object literal may only specify known properties, and 'data' does not exist in type 'PaginatedOrder'.ts(2353)

En 'should initialize ordersCriteria from campaignDetail on init':

Property 'countryCode' does not exist on type 'OrdersCriteria'. Did you mean 'countryId'?ts(2551)

En 'should clear orders when formDirty is set to true':

Object literal may only specify known properties, and 'data' does not exist in type 'PaginatedOrder'.ts(2353)

Te paso las clases que usa el componente:

import { ICriteriaMarketplacebase } from "../core/ICriteriaMarketplacebase"
import { ICriteriaCountrybase } from "../core/ICriteriaCountrybase"
import { ICriteriaOwnerbase } from "../core/ICriteriaOwnerbase"
import { ICustomer } from "../model/customer"
import { CustomAttribute } from "../model/customAttribute";

export interface ICriteriaBase {
  pageNumber: number;
  pageSize: number;
  orderBy: string;
  orderDirection: string;
}

export interface IOrder {
  id: number
  owner: string
  omegaId: string
  numberPlate: string
  marketplace: string
  mkOrderId: string
  mkItemOrderId: string
  customer: ICustomer
  campaignInfo: ICampaignInfo
  orderStatus: string
  cancelationReason: string
  insuranceReference: string
  orderHeaderPurchaseDate: string
  orderHeaderTimeAgoPurchaseDate: string
  countryValidationDate: string
  alert: boolean
  timeAgoValidationDate: string
  orderHeaderLastUpdateDate: string
  lastUpdateOmega: string
  previousOrderStatus: string
  orderPricingInfo: IOrderPricingInfo
}

export interface ICampaignInfo {
  campaignCountryId: string
  campaignParentBrandModel: string
  campaignGroupEngineType: string
  campaignGroupConfiguration: string
  campaignOmegaId: string
  campaignName: string
}

export interface IOrderPricingInfo {
  price: number
  yearKms: number
  termInMonths: number
  monthFee: number
  currency: string
}

export class OrdersCriteria implements ICriteriaBase, ICriteriaCountrybase, ICriteriaOwnerbase, ICriteriaMarketplacebase {
  constructor(
    public ownerId: string = '',
    public countryId: string = '',
    public marketplaceDelegationId: string = '',
    public orderId: string = '',
    public status: string = '',
    public campaignId: string = '',
    public customerVehicle: string = '',
    public purchaseRangeStart: string = '',
    public purchaseRangeEnd: string = '',
    public lastUpdateRangeStart: string = '',
    public lastUpdateRangeEnd: string = '',
    public haveInsuranceReference: string = '',
    public insuranceReference: string = '',
    public havePlateNumber: string = '',
    public plateNumber: string = '',
    public pageNumber: number = 1,
    public pageSize: number = 10,
    public orderBy: string = '',
    public orderDirection: string = '',
    public dates: string = '',
    public countryCampaignId: string = '',
    public statusList: string[] = []
  ) { }
}

export class OwnersComponentCriteria {
  constructor(
    public ownerId = '',
    public countryId = '',
    public marketplaceDelegationId = '',
    public orderId = '',
    public status = '',
    public filterCampaignId = '',
    public filterCustomerVehicle = '',
    public purchaseDateStart = '',
    public purchaseDateEnd = '',
    public updateDateStart = '',
    public updateDateEnd = '',
    public haveInsuranceReference = '',
    public insuranceReference = '',
    public havePlateNumber = '',
    public plateNumber = ''
  ) { }
}

export interface PaginatedOrder {
  results: IOrder[]
  currentPage: number
  pageCount: number
  pageSize: number
  rowCount: number
  linkTemplate: any
  firstRowOnPage: number
  lastRowOnPage: number
  sort: any
}

export interface OrderResolved {
  order?: IOrder,
  error?: any
}

export class OrderReturnInfo {
  returnOutcomeDay!: string | null;
  returnOutcome: string | undefined;
  returnDate!: string | null;
  businessName: string | undefined;
  city: string | undefined;
  fulfilmentType: string | undefined;
  locationCode: string | undefined;
  postCode: string | undefined;
  address1: string | undefined;
  address2: string | undefined;
  returnReason: string | undefined;
  damageConditions: string | undefined;
  kmrunatReturnRequestDay: string | undefined;
}

export class Order {
  id: number | undefined;
  accountName: string | undefined;
  mkItemOrderId: string | undefined;
  orderStatus: string | undefined;
  countryURI: string | undefined;
  locale: string | undefined;
  omegaId: string | undefined;
  guidIdentification: string | undefined;
  numberPlate: string | undefined;
  iban: string | undefined;
  insuranceReference: string | undefined;
  startDate!: string | null;
  countryValidationDate!: string | null;
  estimatedDeliveryDate!: string | null;
  kmatDelivery: string | undefined;
  vehicleReadinessDate!: string | null;
  defaultCountryUri: string | undefined;
  cancelationReason: string | undefined;
  amazonBillingAgreementId: string | undefined;
  mkOrderId: string | undefined;
  countryMarketplaceId: string | undefined;
  marketplace: string | undefined;
  customerName: string | undefined;
  customer: ICustomer | undefined;
  alert!: boolean | null;
  orderHeaderPurchaseDate!: string | null;
  orderHeaderTimeAgoPurchaseDate: string | undefined;
  orderHeaderLastUpdateDate!: string | null;
  timeAgoValidationDate: string | undefined;
  lastUpdateOmega!: string | null;
  previousOrderStatus: string | undefined;
  contractId: string | undefined;
  quantity!: number | null;
  orderHeaderAlert!: boolean | null;
  orderPartnerCustomAttributes: CustomAttribute[] = [];
  returnInformation: OrderReturnInfo | undefined;
  campaignInfo: ICampaignInfo | undefined;
  marketplaceType: string | undefined;
  orderPricingInfo: IOrderPricingInfo | undefined;
  owner: string | undefined;
  plateNumber: string | undefined;
}

export class AllOrderDataModel {
  leftOrder: Order | undefined;
  rightOrder: Order | undefined;
  result: string | undefined;
  error: string | undefined;
}

export class AllOrderDataModelResolved {
  allOrderDataModel: AllOrderDataModel | undefined;
  error?: any;
}

export class OrderExchangeDTO {
  omegaId: string | undefined;
  marketplaceOrderId: string | undefined;
  reason: string | undefined;
  status: string | undefined;
  cancelOrder: boolean = false;
  countrySource: string | undefined;
}