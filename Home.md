import { TestBed } from '@angular/core/testing';
import { PopupService } from './popup-service.service';
import { ApplicationRef, ComponentFactoryResolver, Injector } from '@angular/core';

describe('PopupService', () => {
  let service: PopupService;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        PopupService,
        {
          provide: ComponentFactoryResolver,
          useValue: jasmine.createSpyObj('ComponentFactoryResolver', ['resolveComponentFactory'])
        },
        {
          provide: ApplicationRef,
          useValue: jasmine.createSpyObj('ApplicationRef', ['attachView', 'detachView'])
        },
        {
          provide: Injector,
          useValue: jasmine.createSpyObj('Injector', ['get'])
        }
      ]
    });

    service = TestBed.inject(PopupService);
  });

  it('should be created', () => {
    expect(service).toBeTruthy();
  });
});
