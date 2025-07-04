import { TestBed } from '@angular/core/testing';
import { PopupService } from './popup-service.service';
import { ComponentFactoryResolver, ApplicationRef, Injector, ComponentRef } from '@angular/core';
import { PopupGlobalInfoPricingsComponent } from './popup-global-info-pricings.component';
import { PricingType } from 'src/app/enums/pricingType';
import { of, Subject } from 'rxjs';

describe('PopupService', () => {
  let service: PopupService;
  let appRefSpy: jasmine.SpyObj<ApplicationRef>;
  let resolverSpy: jasmine.SpyObj<ComponentFactoryResolver>;
  let injectorSpy: jasmine.SpyObj<Injector>;

  const fakeComponentInstance = {
    title: '',
    priceType: null,
    data: null,
    positionTop: 0,
    positionLeft: 0,
    onCloneItem: new Subject<any>()
  };

  const fakeComponentRef: Partial<ComponentRef<PopupGlobalInfoPricingsComponent>> = {
    instance: fakeComponentInstance,
    hostView: {} as any,
    location: {
      nativeElement: document.createElement('div')
    } as any
  };

  beforeEach(() => {
    appRefSpy = jasmine.createSpyObj('ApplicationRef', ['attachView']);
    resolverSpy = jasmine.createSpyObj('ComponentFactoryResolver', ['resolveComponentFactory']);
    injectorSpy = jasmine.createSpyObj('Injector', ['get']);

    TestBed.configureTestingModule({
      providers: [
        { provide: ApplicationRef, useValue: appRefSpy },
        { provide: ComponentFactoryResolver, useValue: resolverSpy },
        { provide: Injector, useValue: injectorSpy },
        PopupService
      ]
    });

    service = TestBed.inject(PopupService);
  });

  it('should be created', () => {
    expect(service).toBeTruthy();
  });
