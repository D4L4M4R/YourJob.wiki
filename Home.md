import { Injectable } from "@angular/core";
import { ProfileType } from "./profile";
import { OwnerModel } from "../model/ownerModel";
import { CountryModel } from "../model/countryModel";
import { Country, Owner } from "../shared/owners/owner";
import { PolicyTypes } from "./common";
import { environment } from "src/environments/environment";
import { HttpClient } from "@angular/common/http";
import { ClaimsModel, LogoutResponse } from "./bffTypes";
import { catchError, map, Observable, of, tap } from "rxjs";
import { response } from "express";

@Injectable({
    providedIn: 'root'
})
export class AuthService {

    claims: ClaimsModel | undefined;

    constructor(private http: HttpClient) { }

    private _userProfile: ProfileType | undefined;
    public get userProfile(): ProfileType | undefined {
        if (this._userProfile === undefined)
            this._userProfile = this.userProfileFill();
        return this._userProfile;
    }

    login() {
        window.location.href = `${environment.bff}auth/login`;
    }

    logout() {
        return this.http.post<LogoutResponse>(`${environment.bff}auth/logout`, null, { withCredentials: true }).subscribe((response) => {
            window.location.href = response.logoutUrl;
        });
    }

    loadClaims(): Observable<ClaimsModel | undefined> {
        return this.http.get<ClaimsModel>(`${environment.bff}auth/claims`, { withCredentials: true }).pipe(
            tap(data => {
                this.claims = data;
            }),
            catchError(() => of(undefined))
        );
    }

    isAdmin() {
        if (this.isAuthenticated()) {
            return this.authorize(PolicyTypes.GlobalAdmin);
        }
        return false;
    }

    isAldUser() {
        if (this.isAuthenticated()) {
            return this.authorize(PolicyTypes.ALDUser);
        }
        return false;
    }

    isLogger() {
        if (this.isAuthenticated()) {
            return this.authorize(PolicyTypes.ALDLogger);
        }
        return false;
    }

    hasModificationPermission(): boolean {
        return this.authorize(PolicyTypes.ALDCampaignManagement);
    }

    resetProfile() {
        this._userProfile = undefined;
    }

    private userProfileFill(): ProfileType | undefined {
        if (!!this.claims) {
            let profileType = new ProfileType();
            profileType.givenName = this.claims.name;
            profileType.surname = this.claims.idTokenClaims.name;
            profileType.email = this.claims.idTokenClaims.preferred_username;
            profileType.roles = this.claims.idTokenClaims?.roles;
            profileType.country = this.claims.idTokenClaims.ctry;
            return profileType;
        }

        return undefined;
    }

    getOwnersFilters(owners: OwnerModel[]): Owner[] {
        let countryClaims = this.getOwnersByClaims();
        var ownersResult: Owner[] = [];
        if (countryClaims) {
            ownersResult = owners.filter(owner => countryClaims?.indexOf(owner.countryCode) !== -1).map(
                ownerApi => new Owner(ownerApi.countryModelName, ownerApi.countryCode)
            );
        }
        else {
            //Return all -> GlobalAdmin
            ownersResult = owners.map(
                ownerApi => new Owner(ownerApi.countryModelName, ownerApi.countryCode));
        }
        return ownersResult.filter(p => !p.name.startsWith('_'));
    }

    getCountriesFilters(ownerId: string, countries: CountryModel[]): Country[] {
        let ownersClaims = this.getOwnersByClaims();
        let countryRestriction: string[] = [];
        if (ownersClaims?.indexOf(ownerId) === -1)
            return [];

        let userProfile = this.userProfile;
        if (userProfile?.roles) {
            const cIDF = 'IDF';
            const cALDFlexCountry = 'ALDExcelBatch_';
            if (ownerId === cIDF) {
                if (!this.authorize(PolicyTypes.GlobalAdmin)) {

                    userProfile?.roles.forEach(element => {
                        if (element.startsWith(cALDFlexCountry)) {
                            countryRestriction!.push(element.split('_')[1].toUpperCase());
                        }
                    });
                }
            }
        }
        //With restriction, only that countries...
        if (countryRestriction?.length > 0) {
            return countries.filter(country => countryRestriction.indexOf(country.CountryCode) !== -1).map(
                country => new Country(ownerId, country.Name,
                    country.CountryCode));
        }
        //Admin or other non ALDExcelBatchUser -> all
        else {
            //Return all -> GlobalAdmin
            return countries.map(
                country => new Country(ownerId, country.Name,
                    country.CountryCode));
        }
    }

    getOwnersByClaims(): string[] | null {
        let countries: string[] = [];
        //take from settings
        let countryRoles = ['DE', 'CZ', 'SK', 'RET', 'ES', 'IT', 'GB', 'FR', 'IDF', 'ES_UAT', 'FR_UAT', 'DE_UAT', 'CZ_UAT', 'SK_UAT', 'RET_UAT'];

        let userProfile = this.userProfile;
        if (userProfile?.roles) {
            //Global Admin -> return empty
            if (this.authorize(PolicyTypes.GlobalAdmin)) {
                return null;
            }
            //Look for roles as countries
            countryRoles.forEach(role => {
                if (userProfile?.roles!.find(r => r === role)) {
                    countries.push(role);
                }
            });
            //For each role in the user
            userProfile?.roles!.forEach(element => {
                if (element === 'ALDExcelBatch' ||
                    element.startsWith('ALDExcelBatch')) {
                    if (countries.indexOf('IDF') === -1)
                        countries.push('IDF');
                }
            });
            if (userProfile.country !== undefined && userProfile.country !== '') {
                switch (userProfile.country.toUpperCase()) {
                    case "ITALY":
                        countries.push('IT');
                        break;
                    case "SPAIN":
                    case "ESPAÑA":
                        countries.push('ES');
                        break;
                    case "FRANCE":
                        countries.push('FR');
                        break;
                    case "GERMANY":
                    case "DEUTSHLAND":
                        countries.push('DE');
                        break;
                    case "GREAT BRITAIN":
                    case "ENGLAND":
                    case "UNITED KINGDOM":
                        countries.push('GB');
                        break;
                    default:
                        countries.push(userProfile.country);
                        break;
                }
            }
        }
        return countries;
    }

    isAuthenticated(): boolean {
        return this.claims != undefined;
        //return this.userProfile !== undefined;
    }

    authorize(policy: PolicyTypes): boolean {
        let roles: string[] = [];
        let rolesAdmin: string[] = ["GlobalAdmin", "ALDAdmin"];
        let rolesALDFlexBatch: string[] = ["ALDExcelBatch_ES", "ALDExcelBatch_GB", "ALDExcelBatch_PL", "ALDExcelBatch_FR", "ALDExcelBatch_BE",
            "ALDExcelBatch_DE", "ALDExcelBatch_NL", "ALDExcelBatch_IT", "ALDExcelBatch_PT", "ALDExcelBatch_DK", "ALDExcelBatch_SE", "ALDExcelBatch_FI",
            "ALDExcelBatch_AT", "ALDExcelBatch_CH", "ALDExcelBatch_HU", "ALDExcelBatch_PE", "ALDExcelBatch_GR", "ALDExcelBatch_RO", "ALDExcelBatch_BG", "ALDExcelBatch_NO", "ALDExcelBatch_TR"];
        switch (policy) {
            case PolicyTypes.AllALDUser:
                roles = ["ALDReports", "ALDUser", "ALDMarketing", "ALDRisk", "ALDStockControl", "ALDLogger", "ALDPartnerLogger", "ALDExcelBatch"];
                roles = [...roles.concat(rolesALDFlexBatch)];
                roles = [...roles.concat(rolesAdmin)];
                break;
            case PolicyTypes.GlobalAdmin:
                roles = ["GlobalAdmin"];
                break;
            case PolicyTypes.ALDAdmin:
                roles = [...rolesAdmin];
                break;
            case PolicyTypes.ALDUser:
                roles = ["ALDReports", "ALDUser", "ALDMarketing", "ALDRisk", "ALDStockControl"];
                roles = [...roles.concat(rolesAdmin)];
                break;
            case PolicyTypes.ALDReports:
                roles = ["ALDReports"];
                roles = [...roles.concat(rolesAdmin)];
                break;
            case PolicyTypes.ALDMarketing:
                roles = ["ALDMarketing"];
                roles = [...roles.concat(rolesAdmin)];
                break;
            case PolicyTypes.Transactions:
                roles = ["ALDRisk"];
                roles = [...roles.concat(rolesAdmin)];
                break;
            case PolicyTypes.StockControl:
                roles = ["ALDStockControl"];
                roles = [...roles.concat(rolesAdmin)];
                break;
            case PolicyTypes.ALDPartnerLogger:
                roles = ["ALDPartnerLogger"];
                roles = [...roles.concat(rolesAdmin)];
                break;
            case PolicyTypes.ALDLoggerAccess:
                roles = ["ALDLogger", "Spain_Validations", "ALDMasterData"];
                roles = [...roles.concat(rolesAdmin)];
                break;
            case PolicyTypes.ALDMasterData:
                roles = ["ALDMasterData"];
                roles = [...roles.concat(rolesAdmin)];
                break;
            case PolicyTypes.ALDFlex:
                roles = ["ALDExcelBatch"];
                roles = [...roles.concat(rolesALDFlexBatch)];
                roles = [...roles.concat(rolesAdmin)];
                break;
            case PolicyTypes.ALDFlexCountry:
                roles = [...rolesALDFlexBatch];
                break;
            case PolicyTypes.Spain_Validations:
                roles = ["Spain_Validations"];
                roles = [...roles.concat(rolesAdmin)];
                break;
            case PolicyTypes.ALDLogger:
                roles = ["GlobalAdmin", "ALDLogger"];
                break;
            case PolicyTypes.CancelCampaignUser:
                roles = ["CancelCampaign"];
                roles = [...roles.concat(rolesAdmin)];
                break;
            case PolicyTypes.SpecialOffersManagement:
                roles = ["SpecialOffersManagement"];
                roles = [...roles.concat(rolesAdmin)];
                break;
            case PolicyTypes.ExchangeOrdersManagement:
                roles = ["ExchangeOrdersManagement"];
                roles = [...roles.concat(rolesAdmin)];
                break;
            case PolicyTypes.ALDCampaignManagement:
                roles = ["ALDCampaignManagement"]
                roles = [...roles.concat(rolesAdmin)];
                break;

        }
        let result: boolean = false;
        roles.forEach(rolToCheck => {
            if (this.userProfile?.roles!.indexOf(rolToCheck) !== -1) {
                result = true;
            }
        });
        return result;
    }
}





Donde ClaimsModel tiene esta estructura:

export interface ClaimsModel {
  name: string;
  username: string;
  idTokenClaims: {
    ctry?: string;
    name?: string;
    preferred_username?: string;
    roles?: string[]; // Array of roles
    tenantId?: string;
  };
  //tenantProfiles: { [key: string]: { tenantId: string } };
}