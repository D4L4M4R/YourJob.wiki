Tampoco me gusta esta solución. He cambiado la llamada loadClaims y la he dejado así:

    loadClaims(): Observable<ClaimsModel | undefined> {
        return this.http.get<ClaimsModel>(`${environment.bff}auth/claims`, { withCredentials: true }).pipe(
            tap(data => {
                this.claims = data;
            }),
            catchError(() => of(undefined))
        );
    }



Ahora necesito adaptar esto:

    this.authBffService.loadClaims().subscribe({
      next: () => {
        if (!this.authBffService.isAuthenticated()) {
          this.login();
        }

        this.setLoginDisplay();
      },
      error: () => {
        this.login();
      }
    });

Para que si la respuesta es undefined o da error, llame a login y sino a setLoginDisplay