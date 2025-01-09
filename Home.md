import { Component, ElementRef, EventEmitter, HostListener, Input, OnInit, Output, ViewChild } from '@angular/core';

@Component({
  selector: 'app-popup-wrapper',
  template: `
    <div
      class="popup"
      [ngStyle]="{ top: positionTop + 'px', left: positionLeft + 'px' }"
      #popup
    >
      <div
        class="popup-header"
        (mousedown)="startDragging($event)"
        (mouseup)="stopDragging()"
      >
        <span>{{ title }}</span>
        <button (click)="close.emit()">X</button>
      </div>
      <div class="popup-body">
        <ng-container #dynamicComponent></ng-container>
      </div>
    </div>
  `,
  styles: [
    `
      .popup {
        position: fixed;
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
    `,
  ],
})
export class PopupWrapperComponent implements OnInit {
  @Input() title: string = '';
  @Output() close = new EventEmitter<void>();

  @ViewChild('popup', { static: true }) popupElement!: ElementRef;

  positionTop: number = 100; // Posición inicial
  positionLeft: number = 100;

  private isDragging = false;
  private startX = 0;
  private startY = 0;

  constructor() {}

  ngOnInit(): void {}

  startDragging(event: MouseEvent): void {
    this.isDragging = true;
    this.startX = event.clientX - this.positionLeft;
    this.startY = event.clientY - this.positionTop;

    // Evitar que el texto se seleccione mientras arrastras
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
}
