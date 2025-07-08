import { ComponentFixture, TestBed } from '@angular/core/testing';
import { BrandsComponent } from './brands.component';
import { OwnersService } from '../owners.service';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
import { of, Subject } from 'rxjs';
import { DebugElement } from '@angular/core';
import { By } from '@angular/platform-browser';

describe('BrandsComponent', () => {
  let component: BrandsComponent;
  let fixture: ComponentFixture<BrandsComponent>;
  let mockOwnersService: any;
  let brandChanged$: Subject<any>;

  beforeEach(async () => {
    brandChanged$ = new Subject();

    mockOwnersService = {
      brandChangedAction$: brandChanged$
    };

    await TestBed.configureTestingModule({
      declarations: [BrandsComponent],
      imports: [FormsModule, ReactiveFormsModule],
      providers: [
        { provide: OwnersService, useValue: mockOwnersService }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(BrandsComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should update FormControl, placeholder, brands and emit value when data is received', () => {
    const spyEmit = spyOn(component.onBrandAssigned, 'next');

    const testData = {
      id: 'BrandA',
      brands: ['BrandA', 'BrandB']
    };

    brandChanged$.next(testData);
    fixture.detectChanges();

    expect(component.brandsFC.value).toBe('BrandA');
    expect(component.brands).toEqual(testData.brands);
    expect(component.placeHolder).toBe('Select one option');
    expect(spyEmit).toHaveBeenCalledWith('BrandA');
  });

  it('should set placeholder to default if brands list is empty or invalid', () => {
    const testData = {
      id: '',
      brands: ['']
    };

    brandChanged$.next(testData);
    fixture.detectChanges();

    expect(component.placeHolder).toBe('Select one owner first with data');
  });
});
