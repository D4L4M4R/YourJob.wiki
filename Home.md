describe('BreadcrumbService', () => {
  let service: BreadcrumbService;
  const originalLocation = window.location;

  beforeEach(() => {
    sessionStorage.clear();

    // ❗️ Sobreescribimos window.location de forma segura
    delete (window as any).location;
    (window as any).location = {
      pathname: '/test/page/456'
    };

    service = new BreadcrumbService();
  });

  afterEach(() => {
    sessionStorage.clear();
    // ❗️ Restauramos el original
    delete (window as any).location;
    (window as any).location = originalLocation;
  });

  it('should store breadcrumb in sessionStorage', () => {
    service.onNavigateTo('TestPage', ['/test/page/456'], { some: 'criteria' });

    const breadcrumbRaw = sessionStorage.getItem('Breadcrumb');
    expect(breadcrumbRaw).toBeTruthy();

    const breadcrumbParsed = JSON.parse(breadcrumbRaw!);
    expect(breadcrumbParsed[0].pageName).toBe('TestPage');
    expect(breadcrumbParsed[0].url).toEqual(['', 'test', 'page', '456']);
    expect(breadcrumbParsed[0].criteria).toEqual({ some: 'criteria' });
  });
});
