beforeEach(async () => {
  mockOwnerService = jasmine.createSpyObj('OwnerService', ['getOwner', 'saveOwner', 'updateOwner']);
  mockRouter = jasmine.createSpyObj('Router', ['navigate']);

  await TestBed.configureTestingModule({
    declarations: [OwnersComponent],
    providers: [
      FormBuilder,
      { provide: OwnerService, useValue: mockOwnerService },
      { provide: Router, useValue: mockRouter },
      {
        provide: ActivatedRoute,
        useValue: {
          paramMap: of({
            get: (key: string) => {
              if (key === 'code') return 'ES';
              return null;
            }
          })
        }
      },
      {
        provide: MatDialog,
        useValue: { open: () => ({ afterClosed: () => of(true) }) }
      }
    ]
  }).compileComponents();

  fixture = TestBed.createComponent(OwnersComponent);
  component = fixture.componentInstance;
  fixture.detectChanges();
});


(component as any).onAddCA(event);
