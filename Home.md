Este método me compila:

  logout(): void {
    this.http.post(this.bffPath + "logout", { withCredentiales: true }).subscribe(() => {
      window.location.href = "/";
    });
  }

Pero este método no:

  getOwners(): Observable<OwnerModel[]> {
    return this.http.get<OwnerModel[]>(this.bffPath + 'Owners/', { withCredentiales: true }).pipe(
      catchError(async (err) => console.log(err))
    );
  }

Me devuelve un error en el return:

Type 'Observable<void | ArrayBuffer>' is not assignable to type 'Observable<OwnerModel[]>'.
  Type 'void | ArrayBuffer' is not assignable to type 'OwnerModel[]'.
    Type 'void' is not assignable to type 'OwnerModel[]'.ts(2322)

Y otro en el withCredentiales:

No overload matches this call.
  Overload 1 of 15, '(url: string, options: { headers?: HttpHeaders | Record<string, string | string[]> | undefined; observe: "events"; context?: HttpContext | undefined; ... 4 more ...; transferCache?: boolean | ... 1 more ... | undefined; }): Observable<...>', gave the following error.
    Object literal may only specify known properties, but 'withCredentiales' does not exist in type '{ headers?: HttpHeaders | Record<string, string | string[]> | undefined; observe: "events"; context?: HttpContext | undefined; params?: HttpParams | Record<...> | undefined; reportProgress?: boolean | undefined; responseType?: "json" | undefined; withCredentials?: boolean | undefined; transferCache?: boolean | ... 1...'. Did you mean to write 'withCredentials'?
  Overload 2 of 15, '(url: string, options: { headers?: HttpHeaders | Record<string, string | string[]> | undefined; observe: "response"; context?: HttpContext | undefined; ... 4 more ...; transferCache?: boolean | ... 1 more ... | undefined; }): Observable<...>', gave the following error.
    Object literal may only specify known properties, but 'withCredentiales' does not exist in type '{ headers?: HttpHeaders | Record<string, string | string[]> | undefined; observe: "response"; context?: HttpContext | undefined; params?: HttpParams | Record<...> | undefined; reportProgress?: boolean | undefined; responseType?: "json" | undefined; withCredentials?: boolean | undefined; transferCache?: boolean | ......'. Did you mean to write 'withCredentials'?
  Overload 3 of 15, '(url: string, options?: { headers?: HttpHeaders | Record<string, string | string[]> | undefined; context?: HttpContext | undefined; observe?: "body" | undefined; ... 4 more ...; transferCache?: boolean | ... 1 more ... | undefined; } | undefined): Observable<...>', gave the following error.
    Object literal may only specify known properties, but 'withCredentiales' does not exist in type '{ headers?: HttpHeaders | Record<string, string | string[]> | undefined; context?: HttpContext | undefined; observe?: "body" | undefined; params?: HttpParams | ... 1 more ... | undefined; reportProgress?: boolean | undefined; responseType?: "json" | undefined; withCredentials?: boolean | undefined; transferCache?: b...'. Did you mean to write 'withCredentials'?ts(2769)