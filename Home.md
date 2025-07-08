import { ComponentFixture, TestBed } from '@angular/core/testing';
import { MarketplacesComponent } from './marketplaces.component';
import { OwnersService } from '../owners.service';
import { Subject } from 'rxjs';
import { FormsModule } from '@angular/forms'; // Por si hay ngModel en el HTML
import { Marketplace } from '../owner';

describe('MarketplacesComponent', () => {
  let component: MarketplacesComponent;
  let fixture: ComponentFixture<MarketplacesComponent>;
  let marketplaceChanged$: Subject<{ marketplaces: Marketplace[], id: string }>;

  beforeEach(() => {
    // Mock del observable
    marketplaceChanged$ = new Subject();

    const mockOwnersService = {
      marketplaceChangedAction$: marketplaceChanged$
    };

    TestBed.configureTestingModule({
      declarations: [MarketplacesComponent],
      imports: [FormsModule], // necesario si usa [(ngModel)]
      providers: [
        { provide: OwnersService, useValue: mockOwnersService }
      ]
    });

    fixture = TestBed.createComponent(MarketplacesComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should update marketplaceId, marketplaces and emit onMarketplaceAssigned on data received', () => {
    const spy = spyOn(component.onMarketplaceAssigned, 'next');
    const testData = {
      marketplaces: [{ id: 'ES', name: 'Spain' }] as Marketplace[],
      id: 'ES'
    };

    // Emitimos el cambio como si viniera del servicio
    marketplaceChanged$.next(testData);

    // Verificamos que actualiza correctamente y emite evento
    expect(component.marketplaceId).toBe('ES');
    expect(component.marketplaces).toEqual(testData.marketplaces);
    expect(spy).toHaveBeenCalledWith('ES');
  });
});
