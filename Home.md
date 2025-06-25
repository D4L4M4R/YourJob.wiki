Tengo estos tipos:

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
  type: string | undefined
}

Y tengo un componente que recibe este valor por parámetro:

@Input() pricings: PricingDetail[] = [];

Pero ahora va a poder recibir tanto un PricingDetail[] como un SalePriceDetail[]

Habría forma de hacer esto:

export class PricingDetailBase {
  pricingId: string | undefined
}

export class PricingDetail extends PricingDetailBase {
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
  downPayment: number | undefined
}
export class LoanDetail extends PricingDetailBase {
  debitInterest: string | undefined
  effectiveInterest: string | undefined
  monthFee: number | undefined
  monthFeeExcludingTaxes: any | undefined
  termInMonths: number | undefined
  totalAmountToBePaid: string | undefined
  downPayment: number | undefined
}

export class SalePriceDetail extends PricingDetailBase {
  price: number | undefined
  priceExcludingTaxes: any | undefined
  type: string | undefined
}

cambiar el tipo por esto:

@Input() pricings: PricingDetailBase[] = [];

Y luego comprobar si lo que me está llegando es de tipo SalePriceDetail[] o PricingDetail[] ?