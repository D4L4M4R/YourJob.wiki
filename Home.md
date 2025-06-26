Con Angular estoy llamando a la api así:

  storeSalePricing(salePrices: SalePriceDetail[] | undefined, campaignId: string, countrySource: string, hasChanged: boolean, headers: HttpHeaders): Observable<any> {

        console.log('storeSalePricing: ');
    console.log(salePrices);

    const urlSalePrices = `${environment.uriOmega}Campaigns/${this.isDraft?"drafts/":""}cid/${campaignId}/SalePrices?countrySource=${countrySource}`;

    if (!hasChanged)
      return of({ status: EnumStatusApiCall.NoCall, message: EnumStatusApiCall.NoCall });

    if (salePrices && salePrices.length > 0)
      return this.http.put(urlSalePrices, salePrices, { headers: headers, responseType: 'text' as 'json' }).pipe(
        map(response => this.handleResponse(response)), catchError(this.handleHttpErrorWithNoError));
    else
      return this.http.delete(urlSalePrices, { headers: headers, responseType: 'text' as 'json' }).pipe(
        map(response => this.handleResponse(response)), catchError(this.handleHttpErrorWithNoError));
  }


El console.log pinta esto:

[
    {
        "0": {
            "pricingId": "1111111",
            "price": 123123,
            "priceExcludingTaxes": 12300,
            "type": "B2B"
        },
        "1": {
            "pricingId": "2222222",
            "price": 456456,
            "priceExcludingTaxes": 123123,
            "type": "B2C"
        }
    }
]Pero a la api en .Net le llega una lista con 1 elemento con todas las propiedades a null