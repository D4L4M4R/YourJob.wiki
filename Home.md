Tengo en el componente padre esto:
this.mainForm = this.fb.group({
      lease: this.fb.array([]),
      loan: this.fb.array([]),
      sale: this.fb.array([]),

      leaseForm: this.fb.group({
        annualMileageUnit: [null, [Validators.required]],
        yearKms: [null, [Validators.required]],
        termInMonths: [null, [Validators.required]],
        monthFee: [null, [Validators.required, decimalValidator(false)]],
        monthFeeExcludingTaxes: [null],
        debitInterest: [null],
        effectiveInterest: [null],
        totalAmountToBePaid: [null],
        excessMileageRate: [null],
        underMileageRate: [null],
        serviceRates: [[]],
        pricingId: [null, [Validators.required]],
        downPayment: [null],
        vat: [null],
      }),
      loanForm: this.fb.group({
        annualMileageUnit: [null, [Validators.required]],
        yearKms: [null, [Validators.required]],
        termInMonths: [null, [Validators.required]],
        monthFee: [null, [Validators.required, decimalValidator(false)]],
        monthFeeExcludingTaxes: [null],
        debitInterest: [null],
        effectiveInterest: [null],
        totalAmountToBePaid: [null],
        excessMileageRate: [null],
        underMileageRate: [null],
        serviceRates: [[]],
        pricingId: [null, [Validators.required]],
        downPayment: [null],
        vat: [null],
      }),
      saleForm: this.fb.group({
        pricingId: [null, [Validators.required]],
        price: [null, [Validators.required]],
        priceExcludingTaxes: [null],
        vat: [null],
        type: [null]
      }),
    });

 donde inicializo la lista de salePrices así:

      if (this.campaignDetailResolved && this.campaignDetailResolved?.campaignModificationEntity) {
        this.campaignDetailResolved.campaignModificationEntity.salePrices = [
          {
            price: 112000,
            pricingId: "10",
            type: "B2C",
            priceExcludingTaxes: 110000
          },
          {
            price: 39000,
            pricingId: "18",
            type: "B2B",
            priceExcludingTaxes: 37200
          }
        ];
      }

Al componente PricingListComponent le llega la lista con los 2 elementos:

@Input() pricings: PricingDetailBase[] = [];
@Input() pricingType!: PricingType;

y al componente PricingListItemComponent le llega cada pricing detalle:

@Input() pricing!: PricingDetailBase;
@Input() pricingType!: PricingType;

Pero cuando en el html de PricingListItemComponent muestro el type, ese no tiene valor, y si hago un console log, me muestra esto:
{
    "pricingId": "10",
    "price": 112000,
    "priceExcludingTaxes": 110000,
    "vat": null,
    "type": null
}
{
    "pricingId": "18",
    "price": 39000,
    "priceExcludingTaxes": 37200,
    "vat": null,
    "type": null
}
