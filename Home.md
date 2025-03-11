    loadClaims() {
        this.http.get<Claim[]>(`${environment.bff}auth/claims`, { withCredentials: true }).subscribe(data => {
            this.claims = data;
        });
    }


this.authBffService.loadClaims();
    if (!this.authBffService.isAuthenticated())
    {
      this.login();
    }