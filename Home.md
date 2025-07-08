import { ComponentFixture, TestBed } from '@angular/core/testing';
import { BreadcrumbComponent } from './breadcrumb.component';
import { BreadcrumbService } from './breadcrumbService';
import { Router, ActivatedRoute, UrlSerializer } from '@angular/router';
import { of, Subject } from 'rxjs';
import { Component } from '@angular/core';

describe('BreadcrumbComponent', () => {
  let component: BreadcrumbComponent;
  let fixture: ComponentFixture<BreadcrumbComponent>;
  let breadcrumbServiceMock: any;
  let routerMock: any;
  let activatedRouteMock: any;
  let urlSerializerMock: any;

  beforeEach(async () => {
    breadcrumbServiceMock = {
      getBreadCrumb: jasmine.createSpy('getBreadCrumb').and.returnValue([]),
      navigateToAction$: new Subject(),
      goBackSubjectAction$: new Subject(),
      goBack: jasmine.createSpy('goBack'),
    };

    routerMock = {
      navigateByUrl: jasmine.createSpy('navigateByUrl'),
    };

    activatedRouteMock = {};
    urlSerializerMock = {};

    await TestBed.configureTestingModule({
      declarations: [BreadcrumbComponent],
      providers: [
        { provide: BreadcrumbService, useValue: breadcrumbServiceMock },
        { provide: Router, useValue: routerMock },
        { provide: ActivatedRoute, useValue: activatedRouteMock },
        { provide: UrlSerializer, useValue: urlSerializerMock },
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(BreadcrumbComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should call navigateByUrl on navigateTo with params', () => {
    component.basePath = '/base';
    component.navigateTo(['path'], null, { id: 123 });
    expect(routerMock.navigateByUrl).toHaveBeenCalledWith('/base/path?id=123', { relativeTo: activatedRouteMock });
  });

  it('should call goBack and navigateByUrl if navigation data is returned', () => {
    const fakeNavigationData = {
      url: ['/returnedPath'],
      extras: { queryParams: { foo: 'bar' } },
    };
    breadcrumbServiceMock.goBack.and.returnValue(fakeNavigationData);

    component.goBack();

    expect(routerMock.navigateByUrl).toHaveBeenCalledWith('/returnedPath?foo=bar');
  });

  it('should subscribe to navigateToAction$ and call navigateTo', () => {
    spyOn(component, 'navigateTo');
    const navData = { pageNameFrom: 'page', navigateTo: ['x'], criteria: {}, params: {} };
    breadcrumbServiceMock.navigateToAction$.next(navData);

    expect(component.navigateTo).toHaveBeenCalledWith(['x'], {}, {});
  });

  it('should subscribe to goBackSubjectAction$ and call goBack', () => {
    spyOn(component, 'goBack');
    breadcrumbServiceMock.goBackSubjectAction$.next({ pageNavigateTo: 'page' });

    expect(component.goBack).toHaveBeenCalledWith('page');
  });
});
