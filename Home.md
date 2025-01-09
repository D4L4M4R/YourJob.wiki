import {
  Component,
  EventEmitter,
  Input,
  OnInit,
  Output,
  ViewChild,
  ViewContainerRef,
  ComponentFactoryResolver,
} from '@angular/core';

@Component({
  selector: 'app-popup-wrapper',
  template: `
    <div class="popup">
      <div class="popup-header">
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
    `,
  ],
})
export class PopupWrapperComponent implements OnInit {
  @Input() title: string = '';
  @Input() component: any;
  @Input() data: any;
  @Output() close = new EventEmitter<void>();
  @ViewChild('dynamicComponent', { read: ViewContainerRef }) dynamicComponent!: ViewContainerRef;

  constructor(private resolver: ComponentFactoryResolver) {}

  ngOnInit(): void {
    const factory = this.resolver.resolveComponentFactory(this.component);
    const componentRef = this.dynamicComponent.createComponent(factory);
    if (this.data) {
      Object.assign(componentRef.instance, this.data);
    }

    // Propagar eventos desde el hijo
    if (componentRef.instance['outputEvent']) {
      componentRef.instance['outputEvent'].subscribe((event: any) =>
        this.close.emit(event)
      );
    }
  }
}
