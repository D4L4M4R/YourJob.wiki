De este componente:

import { animate, style, transition, trigger } from '@angular/animations';
import { Component, Input } from '@angular/core';
import { ImageDetail } from 'src/app/campaign-modification/campaign-detail';
import { EnumViewImageType } from 'src/app/enums/enumViewImageType';

@Component({
  selector: 'pm-carrusel',
  templateUrl: './carrusel.component.html',
  styleUrls: ['./carrusel.component.css'],
  animations: [
    trigger('fadeInOut', [
      transition(':enter', [
        style({ opacity: 0 }),
        animate('600ms', style({ opacity: 1 }))
      ]),
      transition(':leave', [
        animate('600ms', style({ opacity: 0 }))
      ])
    ])
  ]
})
export class CarruselComponent {
  @Input() images: ImageDetail[] = [];
  currentIndex: number = 0;
  prev() {
    if (this.currentIndex > 0) {
      this.currentIndex--;
    }
    else {
      this.currentIndex = this.images.length - 1;
    }
  }
  next() {
    if (this.currentIndex < this.images.length - 1) {
      this.currentIndex++;
    }
    else {
      this.currentIndex = 0;
    }
  }
  getImageType(index:string | undefined):string{
    if(!index) {
      return '';
    }
    var result = EnumViewImageType[parseInt(index)];
    if(result===undefined || result === '')
      return index;
    else
      return '';
  }
}

Tengo esto:

import { ComponentFixture, TestBed } from '@angular/core/testing';

import { CarruselComponent } from './carrusel.component';

describe('CarruselComponent', () => {
  let component: CarruselComponent;
  let fixture: ComponentFixture<CarruselComponent>;

  beforeEach(() => {
    TestBed.configureTestingModule({
      declarations: [CarruselComponent]
    });
    fixture = TestBed.createComponent(CarruselComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});
