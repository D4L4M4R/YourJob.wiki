Ahora este componente:

import { Component, EventEmitter, Input, OnInit, Output, SimpleChanges } from '@angular/core';
import { OwnersService } from '../owners.service';
import { FormControl } from '@angular/forms';
import { Observable, map, startWith } from 'rxjs';

@Component({
  selector: 'pm-brands',
  templateUrl: './brands.component.html',
  styleUrls: ['./brands.component.css']})
export class BrandsComponent implements OnInit {

  @Input() loading: boolean = false;  
  @Output() onBrandAssigned = new EventEmitter();

  placeHolder = "Select one owner first with data";
  brandsFC = new FormControl();
  brands: string[] = [];
  brandsFiltered: Observable<string[]> | undefined;

  constructor(private ownersService:OwnersService) { }

  ngOnInit(): void {
    this.brandsFiltered = this.brandsFC.valueChanges
        .pipe(
          startWith(''),
          map(value => this.filterBrands(value))
        );

    this.brandsFC.valueChanges.subscribe(value => {
      this.onBrandAssigned.next(value);
    });
    this.ownersService.brandChangedAction$.subscribe((data) => 
    {
      this.brandsFC.setValue(data.id);
      if(data.brands && data.brands.length>0 && data.brands[0]!=='')
      {
        this.placeHolder = "Select one option";
      }
      else
      {
        this.placeHolder = "Select one owner first with data";
      }
      this.brands = data.brands;
      this.onBrandAssigned.next(this.brandsFC.value);
    });
  }
  onChange($event: Event) {
    this.onBrandAssigned.next(this.brandsFC.value);
  }
  ngOnChanges(changes: SimpleChanges): void {
    this.onBrandAssigned.next(this.brandsFC.value);
  }  
  private filterBrands(value: string): string[] {
    const filterValue = value.toLowerCase();
    return this.brands!.filter(option => option.toLowerCase().includes(filterValue));
  }
}


