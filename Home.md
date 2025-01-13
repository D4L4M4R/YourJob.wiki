Tengo este componente en Angular que lo que hace es mostrar un popup y dentro un componente u otro en función de los parámetros recibidos:

import { Component, ComponentRef, ElementRef, EventEmitter, HostListener, Input, OnDestroy, OnInit, Output, ViewChild } from '@angular/core';
import { PopupService } from './popup-service.service';
import { PricingType } from 'src/app/enums/pricingType';
import { MasterData } from 'src/app/masterData/masterData';

@Component({
  selector: 'pm-popup-global-info-pricings',
  templateUrl: './popup-global-info-pricings.component.html',
  styleUrls: ['./popup-global-info-pricings.component.css']
})
export class PopupGlobalInfoPricingsComponent implements OnInit, OnDestroy {
  @Input() title: string = '';
  @Input() positionTop?: number = 100;
  @Input() positionLeft?: number = 100;
  //@Input() component: any;
  @Input() priceType!: PricingType;
  @Input() mileageUnits: MasterData[] = [];
  @Input() data: any;

  @Output() onCloneItem = new EventEmitter();

  @ViewChild('popup', { static: true }) popupElement!: ElementRef;

  constructor(private popupService: PopupService) { }

  public isVisible: boolean = true;

  pricingTypeEnum = PricingType;

  private childComponentRef!: ComponentRef<any>;
  private isDragging = false;
  private startX = 0;
  private startY = 0;

  ngOnInit(): void {
    console.log('Popup data: ');
    console.log('priceType: ' + this.priceType);
    console.log(this.data);
  }

  startDragging(event: MouseEvent): void {
    this.isDragging = true;
    this.startX = event.clientX - this.positionLeft!;
    this.startY = event.clientY - this.positionTop!;

    // Avoid to select the text while you drag
    event.preventDefault();
  }

  @HostListener('document:mousemove', ['$event'])
  onDragging(event: MouseEvent): void {
    if (!this.isDragging) return;

    this.positionLeft = event.clientX - this.startX;
    this.positionTop = event.clientY - this.startY;
  }

  stopDragging(): void {
    this.isDragging = false;
  }

  closePopup(): void {
    this.popupService.closePopup();
    this.isVisible = false;
  }

  ngOnDestroy(): void {
    this.childComponentRef?.destroy();
  }

  cloneItem(data: any): void {
    this.onCloneItem.emit(data);
  }
}

Este es su html:

<div class="popup"
     [style.top.px]="positionTop"
     [style.left.px]="positionLeft"
     *ngIf="isVisible">
    <div class="popup-header"
         (mousedown)="startDragging($event)"
         (mouseup)="stopDragging()">
        <span>{{ title }}</span>
        <button (click)="closePopup()">X</button>
    </div>
    <div class="popup-body">
        <ng-container *ngIf="pricingTypeEnum[priceType]=='lease' && !!data">
            <div>
                <pm-pricing-list [mileageUnits]="mileageUnits"
                                 [pricings]="data"
                                 [pricingType]="priceType"
                                 [disabled]="true"
                                 [canClone]="true"
                                 (onCloneItem)="cloneItem($event)"></pm-pricing-list>
            </div>
        </ng-container>

        <ng-container *ngIf="pricingTypeEnum[priceType]=='loan' && !!data">
            <div [ngClass]="'col-12 content-pricing-list'">
                <pm-pricing-list [mileageUnits]="mileageUnits"
                                 [pricings]="data"
                                 [pricingType]="priceType"
                                 [disabled]="true"
                                 [canClone]="true"
                                 (onCloneItem)="cloneItem($event)"></pm-pricing-list>
            </div>
        </ng-container>

        <ng-container *ngIf="pricingTypeEnum[priceType]=='sale' && !!data">

        </ng-container>
    </div>
</div>


Luego tengo un componente aparte MarketplacePricingsComponent con un botón que llama al método openModal que llama a un servicio que abrirá un popup con el componente anterior:

  openModal(event: MouseEvent, pricingType: PricingType): void {
    const buttonRect = (event.target as HTMLElement).getBoundingClientRect();

    this.popupService.openPopup(`Global ${PricingType[pricingType]} pricings`,
      pricingType,
      this.campaignPricings,
      buttonRect.bottom,
      buttonRect.left
    );
  }

El servicio que se encarga de abrir el popup es este:

import { Injectable, ComponentRef, ComponentFactoryResolver, ApplicationRef, Injector } from '@angular/core';
import { PopupGlobalInfoPricingsComponent } from './popup-global-info-pricings.component';
import { PricingType } from 'src/app/enums/pricingType';

@Injectable({
  providedIn: 'root',
})
export class PopupService {
  private popupControl?: ComponentRef<any>;
  private isPopupOpen: boolean = false;

  constructor(
    private resolver: ComponentFactoryResolver,
    private appRef: ApplicationRef,
    private injector: Injector
  ) { }

  openPopup(title: string, priceType: PricingType, data?: any, positionTop?: number, positionLeft?: number): void {
    if (this.isPopupOpen) return;

    const factory = this.resolver.resolveComponentFactory(PopupGlobalInfoPricingsComponent);
    this.popupControl = factory.create(this.injector);

    this.popupControl.instance.title = title;
    this.popupControl.instance.priceType = priceType;
    this.popupControl.instance.data = data;
    this.popupControl.instance.positionTop = positionTop;
    this.popupControl.instance.positionLeft = positionLeft;

    this.appRef.attachView(this.popupControl.hostView);
    document.body.appendChild(this.popupControl.location.nativeElement);

    this.isPopupOpen = true;
  }

  closePopup(): void {
    if (this.popupControl){
      this.appRef.detachView(this.popupControl.hostView);
      this.popupControl.destroy();
    }

    this.isPopupOpen = false;
  }
}


El control PopupGlobalInfoPricingsComponent emite el evento que lanza su control hijo, pero necesito que el servicio que abre el popup devuelva el evento lanzado por PopupGlobalInfoPricingsComponent para poder capturarlo desde donde se llama al método openPopup.
Quizás con un subscribe. ¿Me puedes ayudar?