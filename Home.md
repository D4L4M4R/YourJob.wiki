A class member cannot have the 'const' keyword.ts(1248)

const CLAIMS_KEY = "userClaims";
const CLAIMS_EXPIRATION_MINUTES = 30; // Expiración en minutos

loadClaims(): Observable<ClaimsModel | undefined> {
    const storedClaims = sessionStorage.getItem(CLAIMS_KEY);

    if (storedClaims) {
        const parsedData = JSON.parse(storedClaims);
        const now = new Date().getTime();
        const expirationTime = parsedData.timestamp + CLAIMS_EXPIRATION_MINUTES * 60 * 1000;

        if (now < expirationTime) {
            this.claims = parsedData.claims;
            return of(this.claims);
        } else {
            sessionStorage.removeItem(CLAIMS_KEY); // Claims expirados, eliminamos
        }
    }

    return this.http.get<ClaimsModel>(`${environment.bff}auth/claims`, { withCredentials: true }).pipe(
        tap(data => {
            this.claims = data;
            sessionStorage.setItem(CLAIMS_KEY, JSON.stringify({
                claims: data,
                timestamp: new Date().getTime() // Guardamos el timestamp
            }));
        }),
        catchError(() => of(undefined))
    );
}
