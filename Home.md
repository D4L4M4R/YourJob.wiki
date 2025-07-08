import { BreadcrumbService, DataBreadCrumb } from './breadcrumb.service';
import { BreadcrumbComponent } from './breadcrumb.component';
import { fakeAsync, tick } from '@angular/core/testing';

describe('BreadcrumbService', () => {
  let service: BreadcrumbService;

  beforeEach(() => {
    sessionStorage.clear();
    service = new BreadcrumbService();
  });

  it('should emit correct data when calling onNavigateTo', (done) => {
    const pageNameFrom = 'TestPage';
    const navigateTo = ['/page', '123'];
    const criteria = { search: 'abc' };
    const params = { sort: 'desc' };

    service.navigateToAction$.subscribe((data) => {
      expect(data.pageNameFrom).toBe(pageNameFrom);
      expect(data.navigateTo).toEqual(navigateTo);
      expect(data.criteria).toEqual(criteria);
      expect(data.params).toEqual(params);
      done();
    });

    // Simula que estás en una URL
    spyOnProperty(window, 'location').and.returnValue({
      pathname: '/page/123'
    } as Location);

    service.onNavigateTo(pageNameFrom, navigateTo, criteria, params);
  });

  it('should store breadcrumb in sessionStorage', () => {
    const pageNameFrom = 'TestPage';
    const navigateTo = ['/page'];
    const criteria = { filter: 'x' };

    spyOnProperty(window, 'location').and.returnValue({
      pathname: '/page'
    } as Location);

    service.onNavigateTo(pageNameFrom, navigateTo, criteria);

    const breadcrumbRaw = sessionStorage.getItem('Breadcrumb');
    expect(breadcrumbRaw).toBeTruthy();

    const breadcrumbParsed: DataBreadCrumb[] = JSON.parse(breadcrumbRaw!);
    expect(breadcrumbParsed.length).toBe(1);
    expect(breadcrumbParsed[0].pageName).toBe(pageNameFrom);
    expect(breadcrumbParsed[0].criteria).toEqual(criteria);
    expect(breadcrumbParsed[0].url).toEqual(['', 'page']); // split de /page
  });
});
