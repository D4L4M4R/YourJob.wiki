loadClaims(): Observable<Claim[]> {
  return this.http.get<Claim[]>(`${environment.bff}auth/claims`, { withCredentials: true }).pipe(
    tap(data => this.claims = data) // Guarda los claims cuando la respuesta llega
  );
}


this.authBffService.loadClaims().subscribe(() => {
    if (!this.authBffService.isAuthenticated()) {
      this.login();
    }
  });
