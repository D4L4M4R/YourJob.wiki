getClaims(): void {
  this.http.get<{ type: string; value: string }[]>('https://localhost:7234/bff/getClaims', {
    withCredentials: true
  }).subscribe(
    claims => console.log("Claims del usuario:", claims),
    err => console.error("Error obteniendo claims:", err)
  );
}
