Tengo esta llamada en un service:

  addNote(campaignId: string, noteDetail: NoteDetail): Observable<NoteDetail | EntityTrackerError> {
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    const url = `${environment.omegaConsoleAPIUrl}Campaigns/${campaignId}`;

    return this.http.put<NoteDetail>(url, noteDetail, { headers: headers, responseType: 'text' as 'json' })
    .pipe(
      catchError(err => this.handleHttpError(err))
    );
  }

Y la estoy llamando desde el componente así:

      this.subAdd = this.noteModificationService.addNote(this.campaignDetailResolved?.campaignDetail?.campaignId!, noteData)
        .subscribe({
          next: (createdNote) => {
            //Get the note inserted in the API
            this.notes.push(createdNote);
          },
          error: (err) => {
            console.error('Error retrieving custom attributes');
            return;
          }
        });


pero this.notes.push(createdNote);
me da este error:

Argument of type 'NoteDetail | EntityTrackerError' is not assignable to parameter of type 'NoteDetail'.
  Type 'EntityTrackerError' is missing the following properties from type 'NoteDetail': id, date, isPersonal, contentts(2345)