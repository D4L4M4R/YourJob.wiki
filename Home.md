describe('BreadcrumbService', () => {
  let service: BreadcrumbService;

  beforeEach(() => {
    sessionStorage.clear();
    service = new BreadcrumbService();
  });

  it('should store breadcrumb in sessionStorage', () => {
    const fakePath = ['/', 'home', 'page'];
    spyOnProperty(window, 'location', 'get').and.returnValue({ pathname: fakePath.join('/') } as Location);
    
    service['addNavigateElement']('testPage', { foo: 'bar' });

    const stored = JSON.parse(sessionStorage.getItem('Breadcrumb')!);
    expect(stored.length).toBe(1);
    expect(stored[0].pageName).toBe('testPage');
    expect(stored[0].criteria).toEqual({ foo: 'bar' });
  });
});



it('should store breadcrumb in sessionStorage', () => {
  const spy = spyOn(sessionStorage, 'setItem');

  // Ejecuta navegación
  service['breadcrumb'] = [];
  (service as any).addNavigateElement('myPage', { test: 123 });

  expect(spy).toHaveBeenCalledWith('Breadcrumb', jasmine.any(String));

  const payload = JSON.parse(spy.calls.mostRecent().args[1]);
  expect(payload[0].pageName).toBe('myPage');
  expect(payload[0].criteria).toEqual({ test: 123 });
});
