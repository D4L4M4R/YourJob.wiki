Tengo este control que 

import { Component, ComponentRef, ElementRef, EventEmitter, HostListener, Input, OnDestroy, OnInit, Output, ViewChild } from '@angular/core';
import { PopupService } from './popup-service.service';

@Component({
  selector: 'pm-popup-global-info-pricings',
  templateUrl: './popup-global-info-pricings.component.html',
  styleUrls: ['./popup-global-info-pricings.component.css']
})
export class PopupGlobalInfoPricingsComponent implements OnInit, OnDestroy {
  @Input() title: string = '';
  @Input() positionTop?: number = 100;
  @Input() positionLeft?: number = 100;
  @Input() component: any;
  @Input() data: any;
  @Output() close = new EventEmitter<void>();

  @ViewChild('popup', { static: true }) popupElement!: ElementRef;

  constructor(private popupService: PopupService){}

  public isVisible: boolean = true;

  private childComponentRef!: ComponentRef<any>;
  private isDragging = false;
  private startX = 0;
  private startY = 0;

  ngOnInit(): void {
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
    this.childComponentRef?.destroy();
    this.isVisible = false;
  }

  ngOnDestroy(): void {
    this.childComponentRef?.destroy();
  }
}



Este es el servicio que maneja la funcionalidad del popup:

import { Injectable, ComponentRef, ComponentFactoryResolver, ApplicationRef, Injector } from '@angular/core';
import { PopupGlobalInfoPricingsComponent } from './popup-global-info-pricings.component';

@Injectable({
  providedIn: 'root',
})
export class PopupService {
  private isPopupOpen: boolean = false;

  constructor(
    private resolver: ComponentFactoryResolver,
    private appRef: ApplicationRef,
    private injector: Injector
  ) { }

  openPopup(component: any, title: string, data?: any, positionTop?: number, positionLeft?: number): void {

    if (this.isPopupOpen) return;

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

    this.isPopupOpen = true;
  }

  private closePopup(popupRef: ComponentRef<any>): void {
    this.appRef.detachView(popupRef.hostView);
    popupRef.destroy();

    this.isPopupOpen = false;
  }
}
