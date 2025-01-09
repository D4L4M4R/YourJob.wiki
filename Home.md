import {
  Component,
  ComponentRef,
  EventEmitter,
  Input,
  Output,
  ViewChild,
  ViewContainerRef,
  ComponentFactoryResolver,
  OnDestroy,
  AfterViewInit,
} from '@angular/core';

@Component({
  selector: 'app-popup-wrapper',
  template: `
    <div
      class="popup"
      [ngStyle]="{ top: positionTop + 'px', left: positionLeft + 'px' }"
      (mousedown)="bringToFront()"
    >
      <div class="popup-header" (mousedown)="startDragging($event)">
        <span>{{ title }}</span>
        <button (click)="closePopup()">X</button>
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
export class PopupWrapperComponent implements AfterViewInit, OnDestroy {
  @Input() title: string = '';
  @Input() component: any; // Componente que será inyectado dinámicamente
  @Input() data: any; // Datos para el componente dinámico
  @Output() propagateEvent = new EventEmitter<any>(); // Para propagar eventos hacia arriba
  @ViewChild('dynamicComponent', { read: ViewContainerRef }) dynamicComponent!: ViewContainerRef;

  positionTop: number = 100;
  positionLeft: number = 100;

  private isDragging = false;
  private startX = 0;
  private startY = 0;
  private childComponentRef!: ComponentRef<any>;

  constructor(private resolver: ComponentFactoryResolver) {}

  ngAfterViewInit(): void {
    if (this.component) {
      const factory = this.resolver.resolveComponentFactory(this.component);
      this.childComponentRef = this.dynamicComponent.createComponent(factory);

      // Pasar datos al componente hijo
      if (this.data) {
        Object.assign(this.childComponentRef.instance, this.data);
      }

      // Escuchar eventos emitidos por el componente hijo
      if (this.childComponentRef.instance['outputEvent']) {
        this.childComponentRef.instance['outputEvent'].subscribe((event: any) => {
          this.propagateEvent.emit(event);
        });
      }
    }
  }

  startDragging(event: MouseEvent): void {
    this.isDragging = true;
    this.startX = event.clientX - this.positionLeft;
    this.startY = event.clientY - this.positionTop;
    event.preventDefault();
  }

  onDragging(event: MouseEvent): void {
    if (!this.isDragging) return;
    this.positionLeft = event.clientX - this.startX;
    this.positionTop = event.clientY - this.startY;
  }

  stopDragging(): void {
    this.isDragging = false;
  }

  closePopup(): void {
    this.childComponentRef?.destroy(); // Limpia el componente hijo
  }

  bringToFront(): void {
    this.dynamicComponent.element.nativeElement.style.zIndex = `${Date.now()}`;
  }

  ngOnDestroy(): void {
    this.childComponentRef?.destroy();
  }
}
