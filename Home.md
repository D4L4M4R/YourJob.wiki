import { Injectable, ComponentRef, ComponentFactoryResolver, ApplicationRef, Injector } from '@angular/core';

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

  openPopup(component: any, title: string, data?: any): void {
    const factory = this.resolver.resolveComponentFactory(PopupWrapperComponent);
    const popupRef = factory.create(this.injector);

    popupRef.instance.title = title;
    popupRef.instance.component = component;
    popupRef.instance.data = data;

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
