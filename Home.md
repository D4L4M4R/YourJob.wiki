import { BreadcrumbService, DataBreadCrumb } from './breadcrumbService';
import { BreadcrumbComponent } from './breadcrumb.component';

describe('BreadcrumbService', () => {
  let service: BreadcrumbService;

  beforeEach(() => {
    sessionStorage.clear();
    service = new BreadcrumbService();
  });

  it('should emit correct data when calling onNavigateTo', (done) => {
    const expected = {
      pageNameFrom: 'TestPage',
      navigateTo: ['/home'],
      criteria: { filter: 'abc' },
      params: { id: 1 }
    };

    service.navigateToAction$.subscribe(data => {
      expect(data).toEqual(expected);
      done();
    });

    service.onNavigateTo('TestPage', ['/home'], { filter: 'abc' }, { id: 1 });
  });

  it('should emit correct data when calling onGoBack', (done) => {
    service.goBackSubjectAction$.subscribe(data => {
      expect(data).toEqual({ pageNavigateTo: 'PreviousPage' });
      done();
    });

    service.onGoBack('PreviousPage');
  });

  it('should store breadcrumb in sessionStorage', () => {
    const spy = spyOn(sessionStorage, 'setItem').and.callThrough();
    (service as any).addNavigateElement('TestPage', { foo: 'bar' });

    expect(spy).toHaveBeenCalledWith('Breadcrumb', jasmine.any(String));

    const payload = JSON.parse(spy.calls.mostRecent().args[1]);
    expect(payload[0].pageName).toBe('TestPage');
    expect(payload[0].criteria).toEqual({ foo: 'bar' });
  });

  it('should retrieve breadcrumb criteria correctly', () => {
    (service as any).breadcrumb = [
      { pageName: 'TestPage', url: ['/test'], criteria: { test: true } }
    ];

    const result = service.getCriteria('TestPage');
    expect(result).toEqual({ test: true });
  });

  it('should clear breadcrumb on onClear', () => {
    service['breadcrumb'] = [
      { pageName: 'TestPage', url: ['/test'], criteria: {} }
    ];
    service.onClear();

    const stored = sessionStorage.getItem('Breadcrumb');
    expect(stored).toBeNull();
    expect(service['breadcrumb'].length).toBe(0);
  });

  it('should throw error if goBack is called from outside BreadcrumbComponent', () => {
    expect(() => service.goBack({}, 'TestPage')).toThrowError();
  });

  it('should throw error if getBreadCrumb is called from outside BreadcrumbComponent', () => {
    expect(() => service.getBreadCrumb({})).toThrowError();
  });

  it('should go back and return navigation data if valid pageName is provided', () => {
    const breadcrumb: DataBreadCrumb[] = [
      { pageName: 'Page1', url: ['/page1'], criteria: { a: 1 } },
      { pageName: 'Page2', url: ['/page2'], criteria: { b: 2 } },
    ];

    sessionStorage.setItem('Breadcrumb', JSON.stringify(breadcrumb));
    service = new BreadcrumbService();

    const result = service.goBack(new BreadcrumbComponent(), 'Page2');
    expect(result).toEqual({ url: ['/page2'], extras: { queryParams: { b: 2 } } });
  });

  it('should pop the last breadcrumb and return navigation data if no pageName provided', () => {
    const breadcrumb: DataBreadCrumb[] = [
      { pageName: 'Page1', url: ['/page1'], criteria: { a: 1 } },
      { pageName: 'Page2', url: ['/page2'], criteria: { b: 2 } },
    ];

    sessionStorage.setItem('Breadcrumb', JSON.stringify(breadcrumb));
    service = new BreadcrumbService();

    const result = service.goBack(new BreadcrumbComponent());
    expect(result).toEqual({ url: ['/page2'], extras: { queryParams: { b: 2 } } });
  });
});
