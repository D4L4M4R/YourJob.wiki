Tengo este componente en Angular cuya intención es que muestre en una ventana superpuesta un componente recibido por parámetro y sea capaz de relanzar los eventos del componente recibido por parámetro:

import { Component, ComponentRef, ElementRef, EventEmitter, HostListener, Input, OnDestroy, Output, ViewChild } from '@angular/core';

@Component({
  selector: 'pm-popup-global-info-pricings',
  templateUrl: './popup-global-info-pricings.component.html',
  styleUrls: ['./popup-global-info-pricings.component.css']
})
export class PopupGlobalInfoPricingsComponent implements OnDestroy {
  @Input() title: string = '';
  @Input() component: any;
  @Input() data: any;
  @Output() close = new EventEmitter<void>();

  @ViewChild('popup', { static: true }) popupElement!: ElementRef;
  private childComponentRef!: ComponentRef<any>;

  positionTop: number = 100;
  positionLeft: number = 100;

  private isDragging = false;
  private startX = 0;
  private startY = 0;

  startDragging(event: MouseEvent): void {
    this.isDragging = true;
    this.startX = event.clientX - this.positionLeft;
    this.startY = event.clientY - this.positionTop;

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
  }

  ngOnDestroy(): void {
    this.childComponentRef?.destroy();
  }
}


<div class="popup"
     [style.top.px]="positionTop"
     [style.left.px]="positionLeft">
    <div class="popup-header"
         (mousedown)="startDragging($event)"
         (mouseup)="stopDragging()">
        <span>{{ title }}</span>
        <button (click)="closePopup()">X</button>
    </div>
    <div class="popup-body">
        <ng-container #dynamicComponent>
            What is Lorem Ipsum?
            Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the
            industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and
            scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into
            electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of
            Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like
            Aldus PageMaker including versions of Lorem Ipsum.
        </ng-container>
    </div>
</div>


.popup {
  position: fixed;
  top: 50px;
  left: 50px;
  width: 400px;
  border: 1px solid #ccc;
  background: #fff;
  z-index: 1000;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}
.popup-header {
  display: flex;
  justify-content: space-between;
  background: #007bff;
  color: #fff;
  padding: 10px;
  cursor: move;
}
.popup-body {
  padding: 10px;
}


Qué funcionalidad me falta? Además, cuando le doy al botón de cerrar, se llama al método closePopup pero la ventana no se cierra