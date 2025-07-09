import { ComponentFixture, TestBed } from '@angular/core/testing';
import { CarruselComponent } from './carrusel.component';
import { ImageDetail } from 'src/app/campaign-modification/campaign-detail';
import { EnumViewImageType } from 'src/app/enums/enumViewImageType';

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

  describe('prev()', () => {
    it('should decrease currentIndex if greater than 0', () => {
      component.images = [{ url: 'img1' }, { url: 'img2' }] as ImageDetail[];
      component.currentIndex = 1;
      component.prev();
      expect(component.currentIndex).toBe(0);
    });

    it('should wrap around to last index if currentIndex is 0', () => {
      component.images = [{ url: 'img1' }, { url: 'img2' }, { url: 'img3' }] as ImageDetail[];
      component.currentIndex = 0;
      component.prev();
      expect(component.currentIndex).toBe(2);
    });
  });

  describe('next()', () => {
    it('should increase currentIndex if not at the end', () => {
      component.images = [{ url: 'img1' }, { url: 'img2' }] as ImageDetail[];
      component.currentIndex = 0;
      component.next();
      expect(component.currentIndex).toBe(1);
    });

    it('should wrap around to 0 if currentIndex is at the end', () => {
      component.images = [{ url: 'img1' }, { url: 'img2' }] as ImageDetail[];
      component.currentIndex = 1;
      component.next();
      expect(component.currentIndex).toBe(0);
    });
  });

  describe('getImageType()', () => {
    it('should return empty string if index is undefined', () => {
      const result = component.getImageType(undefined);
      expect(result).toBe('');
    });

    it('should return index if parsed enum value is undefined', () => {
      const result = component.getImageType('999'); // Valor inexistente en Enum
      expect(result).toBe('999');
    });

    it('should return empty string if valid enum value found', () => {
      const validIndex = Object.keys(EnumViewImageType)
        .filter(k => !isNaN(Number(k)))[0]; // primer índice numérico como string
      const result = component.getImageType(validIndex);
      expect(result).toBe('');
    });
  });
});
