import { HttpClientTestingModule } from '@angular/common/http/testing';

beforeEach(async () => {
  const mockRoute = {
    parent: { data: of({}) },
    snapshot: {
      paramMap: {
        get: (key: string) => {
          if (key === 'id') return '123';
          if (key === 'code') return 'ES';
          return '';
        }
      }
    },
    queryParams: of({ cdName: 'Test' })
  };

  const mockService = jasmine.createSpyObj('CountryDelegationEmailService', ['getEmailTypes']);
  mockService.getEmailTypes.and.returnValue(of([]));

  await TestBed.configureTestingModule({
    declarations: [CountryDelegationEmailComponent],
    imports: [HttpClientTestingModule], // <== Esto soluciona el error
    providers: [
      { provide: ActivatedRoute, useValue: mockRoute },
      { provide: CountryDelegationEmailService, useValue: mockService },
      OwnersService // <== Se necesita porque lo usa el componente internamente
    ]
  }).compileComponents();

  fixture = TestBed.createComponent(CountryDelegationEmailComponent);
  component = fixture.componentInstance;
});
