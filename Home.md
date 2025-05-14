// campaign-modification-form-status.service.ts
private refreshSubject = new Subject<void>();
refresh$ = this.refreshSubject.asObservable();

public emitRefresh(): void {
  this.refreshSubject.next();
}
