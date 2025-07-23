export class OrderStatusData
{
  constructor(
    public newStatusType:string='',
    public customerEmail: string = '',
    public cancelationReason: string = '',
    public kmatDelivery: string = '',
    public defaultCountryUri: string = '',
    public estimatedDeliveryDate: string = '',
    public iban: string = '',
    public contractId: string = '',
    public numberPlate: string = '',
    public vehicleReadinessDate: string = '',
    public returnReason: string = '',
    public returnOutcome: string = '',
    public kmrunatReturnRequestDay: string = '',
    public damageConditions: string = ''
  ) { }
}

export enum ReturnOutcomeOptions{
  Approved,
  Declined
}

