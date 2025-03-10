Tengo este componente base:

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
    private popupService: PopupServiceBase,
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


Y este que hereda de él:

import { Component, ElementRef, HostListener, Input, OnDestroy, ViewChild } from '@angular/core';
import { PopupService } from './popup-service.service';
import { PricingType } from 'src/app/enums/pricingType';
import { MasterData } from 'src/app/masterData/masterData';
import { FormArray, FormGroup } from '@angular/forms';
import { MatDialog } from '@angular/material/dialog';
import { ComponentPopupBaseComponent } from 'src/app/campaign-modification/controls/component-popup-base/component-popup-base.component';

@Component({
  selector: 'pm-popup-global-info-metadata',
  templateUrl: './popup-global-info-metadata.component.html',
  styleUrls: ['./popup-global-info-metadata.component.css']
})
export class PopupGlobalInfoMetadataComponent extends ComponentPopupBaseComponent {
  @Input() mileageUnits: MasterData[] = [];

  @ViewChild('popup', { static: true }) popupElement!: ElementRef;

  constructor(
    private override popupService: PopupService,
    dialog: MatDialog
  ) {
    super(dialog, popupService);
  }

  pricingTypeEnum = PricingType;

  cloneMetadata(): void {
    const dataFormArray = (this.data as FormGroup).get('customAttributes') as FormArray;
    
    this.onCloneItem.emit(dataFormArray);
    this.closePopup();
  }
}

Pero tengo este error:

Class 'PopupGlobalInfoMetadataComponent' incorrectly extends base class 'ComponentPopupBaseComponent'.
  Types have separate declarations of a private property 'popupService'.ts(2415)

y además:

Property 'popupService' is declared but its value is never read.ts(6138)