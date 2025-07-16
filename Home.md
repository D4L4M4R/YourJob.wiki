import { HttpClient, HttpHeaders } from "@angular/common/http";
import { Injectable } from "@angular/core";
import { catchError, Observable, Subject, switchMap } from "rxjs";
import { EntityTrackerError } from "src/app/core/entityTrackerError";
import { OmegaServiceBase } from "src/app/core/omegaServiceBase.service";
import { environment } from "src/environments/environment";
import { AllDataModel, CountryDelegationEmail, EmailTemplate, EmailType, SearchCountryDelegationEmail, Template, TemplateVariable } from "./countryDelegationEmail";

@Injectable({
  providedIn: 'root'
})

export class CountryDelegationEmailService extends OmegaServiceBase {

  constructor(private http: HttpClient) {
    super();
  }

  private stepSubject = new Subject<string>();
  stepAction$ = this.stepSubject.asObservable();
  stepCriteriaChanged(step: string): void {
    this.stepSubject.next(step);
  }

  step$ = this.stepAction$
    .pipe
    (
      switchMap(step => {
        return step
      })
    );


  public CallToSearch(id:number, templateId: number|null=null, orderby: string='', emailType: string='', locale: string='', country: string='', page:number|undefined=undefined, pageSize: number|undefined=undefined): Observable<CountryDelegationEmail> {
    if(!page){
      page=0
    }
    if(!pageSize){
      pageSize=10;
    }
    let UrlPath = environment.omegaConsoleAPIUrl + "CountryDelegations/" + id + "/CountryDelegationsEmail/" + id+"?templateId=" + templateId+"&orderBy="+orderby+"&emailType="+emailType+"&locale="+locale+"&country="+country+"&page="+(page+1)+"&pageSize="+pageSize;

    return this.http.get<CountryDelegationEmail>(UrlPath)
      .pipe(

        catchError(err => this.handleHttpErrorDeclarative(err)));
  }

  createEmailTemplate(emailTemplate: EmailTemplate):Observable<EmailTemplate | EntityTrackerError> {
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    let UrlPath = environment.omegaConsoleAPIUrl + "emailTemplate";
    return this.http.post<EmailTemplate>(UrlPath, emailTemplate,  { headers})
    .pipe(
      catchError(err => this.handleHttpError(err))
    )
  }
  updateEmailTemplate(emailTemplate: EmailTemplate):Observable<EmailTemplate | EntityTrackerError> {
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    let UrlPath = environment.omegaConsoleAPIUrl + "emailTemplate/" + emailTemplate.Id;
    return this.http.put<EmailTemplate>(UrlPath, emailTemplate,  { headers})
    .pipe(
      catchError(err => this.handleHttpError(err))
    )
  }

  deleteTemplate(templateId:string):Observable<void | EntityTrackerError> {
    let UrlPath = environment.omegaConsoleAPIUrl + "emailTemplate/" + templateId;
    return this.http.delete<void>(UrlPath)
    .pipe(
      catchError(err => this.handleHttpError(err))
    )
  }


  createCountryDelegation(cdId:string, countryDelegationEmailModel: CountryDelegationEmail):Observable<CountryDelegationEmail | EntityTrackerError> {
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    let UrlPath = environment.omegaConsoleAPIUrl + "countryDelegations/" + cdId+'/CountryDelegationsEmail';
    return this.http.post<CountryDelegationEmail>(UrlPath,countryDelegationEmailModel,  { headers})
    .pipe(
      catchError(err => this.handleHttpError(err))
    )
  }

  updateCountryDelegation(countryDelegationEmailModel: CountryDelegationEmail):Observable<CountryDelegationEmail | EntityTrackerError> {
    const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
    let UrlPath = environment.omegaConsoleAPIUrl + "countryDelegations/" + countryDelegationEmailModel.id+'/CountryDelegationsEmail/'+ countryDelegationEmailModel.id;
    return this.http.put<CountryDelegationEmail>(UrlPath,countryDelegationEmailModel,  { headers})
    .pipe(
      catchError(err => this.handleHttpError(err))
    )
  }
  

  getTemplates(cdId: number): Observable<Template[] | EntityTrackerError>{
    let url = environment.omegaConsoleAPIUrl +"Emails/"+cdId+"/Template";
    return this.http.get<Template[]>(url)
      .pipe(
        catchError(err => this.handleHttpError(err))
      );
  }

  getEmailTypes(): Observable<EmailType[] | EntityTrackerError>{
    let url = environment.omegaConsoleAPIUrl +"EmailTypes";
    return this.http.get<EmailType[]>(url)
      .pipe(
        catchError(err => this.handleHttpError(err))
      );
  }

  getFieldVariables(): Observable<string[] | EntityTrackerError>{
    let url = environment.omegaConsoleAPIUrl +"EmailTemplate/GetEmailTemplateVarables";
    return this.http.get<string[]>(url)
      .pipe(
        catchError(err => this.handleHttpError(err))
      );
  }

  getTemplateVariables(countryDelegationId:number, templateId: number): Observable<string[] | EntityTrackerError>{
    let url = environment.omegaConsoleAPIUrl +"Emails/"+countryDelegationId+"/Template/"+templateId;
    return this.http.get<string[]>(url)
      .pipe(
        catchError(err => this.handleHttpError(err))
      );
  }

  resetAllDataModel(data: AllDataModel | undefined) {
    if(data)
    {
      data.searchCountryDelegationEmail = new SearchCountryDelegationEmail('','','');
      data.countryDelegationEmailModel = new CountryDelegationEmail();
    }
  }

  emptyTemplate(): EmailTemplate{
    return new EmailTemplate();
  }
  emptyTemplateVariable(): TemplateVariable{
    return new TemplateVariable();
  }
}
