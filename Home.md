Este es el componente que hace referencia al servicio:

import { Component, Input, OnInit } from '@angular/core';
import { DataBreadCrumb, BreadcrumbService } from './breadcrumbService';
import { ActivatedRoute, NavigationExtras, Params, Router, UrlSerializer } from '@angular/router';

@Component({
  selector: 'app-breadcrumb',
  templateUrl: './breadcrumb.component.html',
  styleUrls: ['./breadcrumb.component.css']
})
export class BreadcrumbComponent implements OnInit {
  @Input() componentKey: string = '';
  @Input() criteria: any | null = null;
  @Input() basePath: string = '';
  @Input() showInterface: boolean = false;

  breadcrumb: DataBreadCrumb[];

  constructor(
    private breadcrumbService: BreadcrumbService,
    private router: Router,
    private activatedRoute: ActivatedRoute,
    private urlSerializer: UrlSerializer
  ) {
    this.breadcrumb = this.breadcrumbService.getBreadCrumb(this);
  }

  ngOnInit(): void {
    this.breadcrumbService.navigateToAction$.subscribe({
      next: (data: { pageNameFrom: string, navigateTo: string[], criteria: any, params: Params | null }) => {
        this.navigateTo(data.navigateTo, data.criteria, data.params);
      },
      error: (error: any) => { console.log(error) }
    });

    this.breadcrumbService.goBackSubjectAction$.subscribe({
      next: (data: { pageNavigateTo?: string; }) => {
        this.goBack(data.pageNavigateTo);
      },
      error: (error: any) => { console.log(error) }
    });
  }

  navigateTo(navigateTo: string[], criteria: any | null = null, params: Params | null = null) {
    const extras: NavigationExtras = {
      relativeTo: this.activatedRoute
    }
    let queryParams = '';
    if(params)
    {
      queryParams+='?';
        for(const key in params){
          if(params.hasOwnProperty(key)){
            queryParams += `${key}=${params[key]}&`;
          }
        }
        queryParams = queryParams.slice(0,-1);
    }
    this.breadcrumb = this.breadcrumbService.getBreadCrumb(this);
    this.router.navigateByUrl(this.basePath + '/' + navigateTo!.join('/')+queryParams, extras);
  }

  goBack(pageNavigateTo?: string) {
    let navigationData = this.breadcrumbService.goBack(this, pageNavigateTo);

    console.log('goBack: ' + JSON.stringify(navigationData));

    if (navigationData && navigationData.url) {
      //navigationData.extras.relativeTo = this.activatedRoute;
      //this.router.navigate(navigationData!.url, navigationData?.extras);

      const basePath = navigationData!.url.join('/');
      let querystring = basePath;
      
      //building the querystring parameters from extras property
      if (navigationData.extras && navigationData.extras.queryParams && Object.keys(navigationData.extras.queryParams).length > 0) {
        querystring = Object.keys(navigationData.extras.queryParams)
          .map(key => `${encodeURIComponent(key)}=${encodeURIComponent(navigationData!.extras!.queryParams![key])}`)
          .join('&');

        querystring = basePath + '?' + querystring;
      }

      this.breadcrumb = this.breadcrumbService.getBreadCrumb(this);
      this.router.navigateByUrl(querystring);
    }
  }
}
