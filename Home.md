getOwners() {
  this.http.get<OwnerModel[]>('https://localhost:7234/bffApi/Owners/', { 
      withCredentials: true 
  }).pipe(
    catchError(err => {
      console.log("Error en getOwners:", err);
      return throwError(() => new Error(err));
    })
  ).subscribe(owners => {
    console.log(owners);
  });
}
