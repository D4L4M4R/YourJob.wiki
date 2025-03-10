Tengo esta clase base:

import { Injectable, ComponentRef, ComponentFactoryResolver, ApplicationRef, Injector } from '@angular/core';
import { Observable, of, Subject } from 'rxjs';

@Injectable({
  providedIn: 'root',
})
export abstract class PopupServiceBase {
  protected popupControl?: ComponentRef<any>;
  protected isPopupOpen: boolean = false;

  protected currentPopupSubject?: Subject<any>;

  constructor(
    private appRef: ApplicationRef,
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


Y esta que hereda de ella:

import { Injectable, ComponentRef, ComponentFactoryResolver, ApplicationRef, Injector } from '@angular/core';
import { Observable, of, Subject } from 'rxjs';
import { PopupGlobalInfoMetadataComponent } from './popup-global-info-metadata.component';
import { PopupServiceBase } from 'src/app/campaign-modification/controls/component-popup-base/popup-service-base.service';

@Injectable({
  providedIn: 'root',
})
export class PopupService extends PopupServiceBase {

  constructor(
    private resolver: ComponentFactoryResolver,
    private override appRef: ApplicationRef,
    private injector: Injector
  ) { 
    super(appRef);
  }

  openPopup(title: string, data?: any, positionTop?: number, positionLeft?: number): Observable<any> {
    if (this.isPopupOpen) return of(null);

    const factory = this.resolver.resolveComponentFactory(PopupGlobalInfoMetadataComponent);
    this.popupControl = factory.create(this.injector);

    this.popupControl.instance.title = title;
    this.popupControl.instance.data = data;
    this.popupControl.instance.positionTop = positionTop;
    this.popupControl.instance.positionLeft = positionLeft;

    this.currentPopupSubject = new Subject<any>();

    this.popupControl.instance.onCloneItem.subscribe((cloneData: any)=> {
      this.currentPopupSubject?.next(cloneData);
    });

    this.appRef.attachView(this.popupControl.hostView);
    document.body.appendChild(this.popupControl.location.nativeElement);

    this.isPopupOpen = true;

    return this.currentPopupSubject?.asObservable();
  }

  // closePopup(): void {
  //   if (this.popupControl){
  //     this.appRef.detachView(this.popupControl.hostView);
  //     this.popupControl.destroy();
  //   }

  //   this.isPopupOpen = false;
  // }
}


pero en PopupService me da este error:

Class 'PopupService' incorrectly extends base class 'PopupServiceBase'.
  Types have separate declarations of a private property 'appRef'.ts(2415)