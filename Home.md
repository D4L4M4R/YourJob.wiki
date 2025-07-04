import { TestBed } from '@angular/core/testing';
import { PopupService } from './popup-service.service';
import { ApplicationRef, ComponentFactoryResolver, ComponentRef, Injector } from '@angular/core';
import { PopupGlobalInfoPricingsComponent } from './popup-global-info-pricings.component';
import { PricingType } from 'src/app/enums/pricingType';
import { Subject, of } from 'rxjs';

describe('PopupService - openPopup()', () => {
  let service: PopupService;
  let resolverSpy: jasmine.SpyObj<ComponentFactoryResolver>;
  let injectorSpy: jasmine.SpyObj<Injector>;

  let fakeInstance: Partial<PopupGlobalInfoPricingsComponent> & { onCloneItem: Subject<any> };
  let fakeComponentRef: Partial<ComponentRef<PopupGlobalInfoPricingsComponent>>;

  beforeEach(() => {
    resolverSpy = jasmine.createSpyObj('ComponentFactoryResolver', ['resolveComponentFactory']);
    injectorSpy = jasmine.createSpyObj('Injector', ['get']);

    // Fake component instance
    fakeInstance = {
      title: '',
      priceType: PricingType.lease,
      data: null,
      positionTop: 0,
      positionLeft: 0,
      onCloneItem: new Subject<any>()
    };

    fakeComponentRef = {
      instance: fakeInstance as PopupGlobalInfoPricingsComponent,
      hostView: {} as any,
      location: {
        nativeElement: document.createElement('div')
      } as any
    };

    const factoryMock = {
      create: () => fakeComponentRef
    };

    resolverSpy.resolveComponentFactory.and.returnValue(factoryMock as any);

    TestBed.configureTestingModule({
      providers: [
        PopupService,
        { provide: ComponentFactoryResolver, useValue: resolverSpy },
        { provide: Injector, useValue: injectorSpy },
        ApplicationRef // usamos la clase real
      ]
    });

    service = TestBed.inject(PopupService);
  });
