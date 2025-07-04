import { Injectable, ComponentRef, ComponentFactoryResolver, ApplicationRef, Injector } from '@angular/core';
import { Observable, Subject } from 'rxjs';

@Injectable({
  providedIn: 'root',
})
export abstract class PopupServiceBase {
  protected popupControl?: ComponentRef<any>;
  protected isPopupOpen: boolean = false;

  protected currentPopupSubject?: Subject<any>;

  constructor(
    protected appRef: ApplicationRef,
  ) { }

  protected abstract openPopup(title: string, data?: any, positionTop?: number, positionLeft?: number): Observable<any>;

  closePopup(): void {
    if (this.popupControl){
      this.appRef.detachView(this.popupControl.hostView);
      this.popupControl.destroy();
    }

    this.isPopupOpen = false;
  }
}
