Cuando se hace click al botón del componente, se llama a este método:

  openModal(event: MouseEvent): void {
    const buttonRect = (event.target as HTMLElement).getBoundingClientRect();

    this.popupService.openPopup(null, 'Nuevo título del modal', {
      someInput: 'Initial data'
    },
      buttonRect.bottom,
      buttonRect.left
    );
  }

Este es el servicio que se encarga de abrir el modal:

import { Injectable, ComponentRef, ComponentFactoryResolver, ApplicationRef, Injector } from '@angular/core';
import { PopupGlobalInfoPricingsComponent } from './popup-global-info-pricings.component';

@Injectable({
  providedIn: 'root',
})
export class PopupService {
  private popups: ComponentRef<any>[] = [];

  constructor(
    private resolver: ComponentFactoryResolver,
    private appRef: ApplicationRef,
    private injector: Injector
  ) {}

  openPopup(component: any, title: string, data?: any, positionTop?: number, positionLeft?: number): void {
    const factory = this.resolver.resolveComponentFactory(PopupGlobalInfoPricingsComponent);
    const popupRef = factory.create(this.injector);

    popupRef.instance.title = title;
    popupRef.instance.component = component;
    popupRef.instance.data = data;
    popupRef.instance.positionTop = positionTop;
    popupRef.instance.positionLeft = positionLeft;

    popupRef.instance.close.subscribe(() => this.closePopup(popupRef));

    this.appRef.attachView(popupRef.hostView);
    document.body.appendChild(popupRef.location.nativeElement);

    this.popups.push(popupRef);
  }

  closePopup(popupRef: ComponentRef<any>): void {
    const index = this.popups.indexOf(popupRef);
    if (index > -1) {
      this.appRef.detachView(popupRef.hostView);
      popupRef.destroy();
      this.popups.splice(index, 1);
    }
  }
}

El problema es que si el usuario le da varias veces al botón se abren varias copias iguales. Cómo puedo evitar abrir más de una ventana?