let newCountryDelegation = this.mapCountryDelegation(this.countryDelegationForm);

Esta es la llamada al servicio:

        newCountryDelegation.countrySource = this.countryDelegation!.countrySource;
        newCountryDelegation.id = this.countryDelegation!.id;
        this.updateSub = this.service.updateCountryDelegation(newCountryDelegation).subscribe(
          {
            next : (data : CountryDelegation | EntityTrackerError) => this.onSaveComplete(<CountryDelegation>data),
            error : (error : EntityTrackerError) => this.onSaveError(error)
          }
        );
      }


  updateCountryDelegation(value: CountryDelegation): Observable<CountryDelegation | EntityTrackerError> {
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    let countryCode = value.countrySource;
    let id = value.id;
    const url = `${environment.omegaConsoleAPIUrl}${this.urlOwners}${countryCode}${this.urlCD}/${id}`;
    return this.http.put<CountryDelegation>(url, value, { headers })
    .pipe(
      catchError(err => this.handleHttpError(err))
    )
  }


[HttpPut("Owners/{countryCode}/CountryDelegations/{id}")]
[Produces("application/json")]
[ProducesResponseType(400)] 
[ProducesResponseType(404)] 
[ProducesResponseType(409)] 
[ProducesResponseType(500)] 
[ProducesResponseType(201)]
[ProducesResponseType(204)]
[Authorize(Policy = "Console")]
public async Task<IActionResult> PutCountryDelegation([FromRoute][Required] string countryCode, [FromRoute][Required] int? id, [FromBody] CountryDelegation countryDelegation)