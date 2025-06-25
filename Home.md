get castedPricings(): SalePriceDetail[] | PricingDetail[] | LoanDetail[] {
    switch (this.pricingType) {
      case PricingType.sale:
        return this.pricings as SalePriceDetail[];
      case PricingType.lease:
        return this.pricings as PricingDetail[];
      case PricingType.loan:
        return this.pricings as LoanDetail[];
    }
  }
