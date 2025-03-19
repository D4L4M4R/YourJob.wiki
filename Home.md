loadClaims(): Observable<ClaimsModel | undefined> {
    const storedClaims = sessionStorage.getItem("userClaims");
    if (storedClaims) {
        this.claims = JSON.parse(storedClaims); // Recuperamos los claims cacheados.
        return of(this.claims);
    }

    return this.http.get<ClaimsModel>(`${environment.bff}auth/claims`, { withCredentials: true }).pipe(
        tap(data => {
            this.claims = data;
            sessionStorage.setItem("userClaims", JSON.stringify(data)); // Cacheamos en SessionStorage
        }),
        catchError(() => of(undefined))
    );
}
