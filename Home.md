import { Injectable } from "@angular/core";
import { NavigationExtras, Params } from "@angular/router";
import { Subject } from "rxjs";
import { BreadcrumbComponent } from "./breadcrumb.component";

export interface DataBreadCrumb {
    pageName: string,
    url: string[],
    criteria: any
}

@Injectable({
    providedIn: 'root'
})
export class BreadcrumbService {
    private readonly sessionBreadCrumbName: string = "Breadcrumb";
    private breadcrumb: DataBreadCrumb[];

    constructor() {
        this.breadcrumb = this.getBreadcrumbFromSessionStorage();
    }

    private navigateToSubject = new Subject<{ pageNameFrom: string, navigateTo: string[], criteria: any | null, params: Params | null }>();
    navigateToAction$ = this.navigateToSubject.asObservable();

    private goBackSubject = new Subject<{ pageNavigateTo?: string }>();
    goBackSubjectAction$ = this.goBackSubject.asObservable();

    /**
     * To be used by other components
     * @param pageNameFrom Identifier of the caller page
     * @param navigateTo path we want to navigate to
     * @param criteria Search/Sort criteria
     */
    onNavigateTo(pageNameFrom: string, navigateTo: string[], criteria: any | null = null, params : Params | null = null): void {
        this.addNavigateElement(pageNameFrom, criteria);

        const dataWithNavigateTo = {
            pageNameFrom: pageNameFrom,
            criteria: criteria,
            navigateTo: navigateTo,
            params: params
        };

        this.navigateToSubject.next(dataWithNavigateTo);
    }

    /**
     * To be used by other components
     * @param pageNavigateTo 
     */
    onGoBack(pageNavigateTo?: string): any {

        const data = {
            pageNavigateTo: pageNavigateTo
        };

        this.goBackSubject.next(data);
    }

    onClear(): void {
       this.clear();
    }

    getCriteria(pageName: string): any | null {
        const item = this.breadcrumb.find(item => item.pageName === pageName);
        return item ? item.criteria : null;
    }

    /**
     * This method is only allowed to be called from BreadcrumbComponent component
     * @param componentCaller Intance of the component who call this method (just pass 'this' value)
     * @param pageNameNavigateTo Identifier of the page who call
     * @returns 
     */
    goBack(componentCaller: any, pageNameNavigateTo?: string): { url: string[], extras: NavigationExtras } | null {

        if (!(componentCaller instanceof BreadcrumbComponent)) {
            throw new Error('This method is only allowed to be called from BreadcrumbComponent component.');   
        }

        let navigationData: { url: string[], extras: NavigationExtras } | null = null;

        if (pageNameNavigateTo) {
            const index = this.breadcrumb.findIndex(item => item.pageName === pageNameNavigateTo);

            if (index !== -1) {
                const url = this.breadcrumb[index].url;
                const criteria = this.breadcrumb[index].criteria;
                
                this.breadcrumb = this.breadcrumb.slice(0, index);
                this.setBreadcrumbIntoSessionStorage(this.breadcrumb);
                
                const navigationExtras = this.getNavigationExtrasFromCriteria(criteria);
                navigationData = { url: url, extras: navigationExtras };
            }
        } else {
            if (this.breadcrumb.length > 0) {
                const lastItem = this.breadcrumb.pop();
                
                if (lastItem) {
                    const navigationExtras = this.getNavigationExtrasFromCriteria(lastItem.criteria);
                    navigationData = { url: lastItem.url, extras: navigationExtras };

                    if (this.breadcrumb.length == 0)
                        this.clear();
                    else
                        this.setBreadcrumbIntoSessionStorage(this.breadcrumb);
                }
            }
        }

        return navigationData;
    }

    /**
     * This method is only allowed to be called from BreadcrumbComponent component
     * @param componentCaller Intance of the component who call this method (just pass 'this' value)
     * @returns 
     */
    getBreadCrumb(componentCaller: any): DataBreadCrumb[] {
        if (!(componentCaller instanceof BreadcrumbComponent)) {
            throw new Error('This method is only allowed to be called from BreadcrumbComponent component.');   
        }

        return this.getBreadcrumbFromSessionStorage();
    }

    private addNavigateElement(pageNameFrom: string, criteria: any | null = null): void {
        const pathSegments = window.location.pathname.split('/');

        // Verify if an element with the same pageName exists
        const existingIndex = this.breadcrumb.findIndex(item => item.pageName === pageNameFrom);
        if (existingIndex !== -1) {
            // If exists, update
            this.breadcrumb[existingIndex] = {
                pageName: pageNameFrom,
                url: pathSegments,
                criteria: criteria
            };
        } else {
            // If not exists, add to array
            const breadcrumbItem: DataBreadCrumb = {
                pageName: pageNameFrom,
                url: pathSegments,
                criteria: criteria
            };
            this.breadcrumb.push(breadcrumbItem);
        }
        
        this.setBreadcrumbIntoSessionStorage(this.breadcrumb);
    }

    private clear(): void {
        sessionStorage.removeItem(this.sessionBreadCrumbName);
        this.breadcrumb = [];
    }

    private setBreadcrumbIntoSessionStorage(breadcrumb: DataBreadCrumb[]): void {
        sessionStorage.setItem(this.sessionBreadCrumbName, JSON.stringify(breadcrumb));
    }

    private getBreadcrumbFromSessionStorage(): DataBreadCrumb[] {
        const breadcrumbString = sessionStorage.getItem(this.sessionBreadCrumbName);
        return breadcrumbString ? JSON.parse(breadcrumbString) : [];
    }

    private getNavigationExtrasFromCriteria(criteria: any): NavigationExtras {
        const queryParams: any = {};
        for (const key in criteria) {
            if (criteria.hasOwnProperty(key)) {
                const value = criteria[key];
                if (value !== null && value !== '' && value !== undefined) {
                    queryParams[key] = value;
                }
            }
        }
        return { queryParams };
    }
}



  onPatchDraft(): void {
    this.sub2 = this.campaignService.patchCampaignDraft(this.campaignDetail?.id!).subscribe(
      {
        next: () => {
          this.campaignDetail!.draft = false;
          this.openDialog("Draft published").afterClosed().subscribe(() => {
              this.navigateToModificationRemovingThisPageFromHistory(this.campaignDetail?.id!);
          });
        },
        error: (error: EntityTrackerError) => {
          let parsedError = this.parseModelStateErrors(error?.friendlyMessage ?? (error?.message ?? 'Some error'));
          this.openDialog(parsedError)
        }
      }
    );
  }


  private navigateToModificationRemovingThisPageFromHistory(omegaId: string): void {
    let path = '/campaignModification';

    this.breadcrumbService.onGoBack();
    this.breadcrumbService.onNavigateTo(PageIdentifier.CampaignDetail, [path, omegaId], null, null);
  }