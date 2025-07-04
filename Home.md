Ahora este componente:

import { Injectable, ComponentFactoryResolver, ApplicationRef, Injector } from '@angular/core';
import { PopupGlobalInfoPricingsComponent } from './popup-global-info-pricings.component';
import { PricingType } from 'src/app/enums/pricingType';
import { Observable, of, Subject } from 'rxjs';
import { PopupServiceBase } from 'src/app/campaign-modification/controls/component-popup-base/popup-service-base.service';

@Injectable({
  providedIn: 'root',
})
export class PopupService extends PopupServiceBase {

  constructor(
    private resolver: ComponentFactoryResolver,
    protected override appRef: ApplicationRef,
    private injector: Injector
  ) { 
    super(appRef);
  }

  openPopup(title: string, priceType: PricingType, data?: any, positionTop?: number, positionLeft?: number): Observable<any> {
    if (this.isPopupOpen) return of(null);

    const factory = this.resolver.resolveComponentFactory(PopupGlobalInfoPricingsComponent);
    this.popupControl = factory.create(this.injector);

    this.popupControl.instance.title = title;
    this.popupControl.instance.priceType = priceType;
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
}

Esto es lo que tengo:

import { TestBed } from "@angular/core/testing";
import { PopupService } from "./popup-service.service";

fdescribe('PopupService', () => {
    let service: PopupService

    beforeEach(() => {
        service = TestBed.inject(PopupService);
    });

    it('should be created', () => {
        expect(service).toBeTruthy();
    });
});