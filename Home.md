  addNote(campaignId: string, noteDetail: NoteDetail): Observable<NoteDetail | EntityTrackerError> {
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    const url = `${environment.omegaConsoleAPIUrl}Campaigns/${campaignId}/Notes`;

    return this.http.post<NoteDetail>(url, noteDetail, { headers: headers, responseType: 'text' as 'json' })
    .pipe(
      catchError(err => this.handleHttpError(err))
    );
  }