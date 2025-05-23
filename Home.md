Tengo este método en el servicio:

  addNote(campaignId: string, noteDetail: NoteDetail): Observable<NoteDetail | EntityTrackerError> {
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    const url = `${environment.omegaConsoleAPIUrl}Campaigns/${campaignId}/Notes`;

    return this.http.put<NoteDetail>(url, noteDetail, { headers: headers, responseType: 'text' as 'json' })
    .pipe(
      catchError(err => this.handleHttpError(err))
    );
  }

pero si lo cambio por esto:

  addNote(campaignId: string, noteDetail: NoteDetail): Observable<NoteDetail> {
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    const url = `${environment.omegaConsoleAPIUrl}Campaigns/${campaignId}/Notes`;

    return this.http.put<NoteDetail>(url, noteDetail, { headers: headers, responseType: 'text' as 'json' })
    .pipe(
      catchError(err => this.handleHttpError(err))
    );
  }

en el return me dice esto:


Type 'Observable<NoteDetail | EntityTrackerError>' is not assignable to type 'Observable<NoteDetail>'.
  Type 'NoteDetail | EntityTrackerError' is not assignable to type 'NoteDetail'.
    Type 'EntityTrackerError' is missing the following properties from type 'NoteDetail': id, date, isPersonal, contentts(2322)