import { Component, ComponentRef, EventEmitter, HostListener, Input, OnDestroy, Output } from '@angular/core';
import { MatDialog } from '@angular/material/dialog';
import { Subscription } from 'rxjs';
import { ComponentBase } from 'src/app/core/componentBase';
import { PopupServiceBase } from './popup-service-base.service';

@Component({
  selector: 'pm-component-popup-base',
  standalone: true,
  imports: [],
  templateUrl: './component-popup-base.component.html',
  styleUrl: './component-popup-base.component.css'
})
export class ComponentPopupBaseComponent extends ComponentBase implements OnDestroy {
  @Input() positionTop?: number = 100;
  @Input() positionLeft?: number = 100;
  @Input() title: string = '';
  @Input() data: any;

  @Output() onCloneItem = new EventEmitter();

  protected isVisible: boolean = true;

  protected childComponentRef!: ComponentRef<any>;
  protected isDragging = false;
  protected startX = 0;
  protected startY = 0;

  subConfirmDialog: Subscription | undefined;

  constructor(
    dialog: MatDialog,
    popupService: PopupServiceBase,
  ) {
    super(dialog);
  }

  protected startDragging(event: MouseEvent): void {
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

  protected stopDragging(): void {
    this.isDragging = false;
  }

  closePopup(): void {
    this.popupService.closePopup();
    this.isVisible = false;
  }

  ngOnDestroy(): void {
    this.childComponentRef?.destroy();

    if (this.subConfirmDialog)
      this.subConfirmDialog.unsubscribe();
  }
}


Por qué me da este error?

Property 'popupService' does not exist on type 'ComponentPopupBaseComponent'.ts(2339)