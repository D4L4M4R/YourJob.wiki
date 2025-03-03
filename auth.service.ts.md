import { Injectable } from "@angular/core";
import { ProfileType } from "./profile";
import { MsalService } from "@azure/msal-angular";
import { OwnerModel } from "../model/ownerModel";
import { CountryModel } from "../model/countryModel";
import { AccountInfo } from "@azure/msal-browser";
import { Country, Owner } from "../shared/owners/owner";
import { PolicyTypes } from "./common";
import { IdTokenClaims } from '@azure/msal-common';

type AppIdTokenClaims = IdTokenClaims & {
    ctry?: string,
  }

@Injectable({
    providedIn: 'root'
  })
  export class AuthService {
    constructor(private authMsalService: MsalService) { }

    private _userProfile: ProfileType | undefined;
    public get userProfile(): ProfileType | undefined {
        if(this._userProfile === undefined)
           this._userProfile = this.userProfileFill();
        return this._userProfile;
    }    
    isAdmin() {
        if(this.isAuthenticated())
        {
            return this.authorize(PolicyTypes.GlobalAdmin);
        }
        return false;
    }
    isAldUser() {
        if(this.isAuthenticated())
        {
            return this.authorize(PolicyTypes.ALDUser);
        }
        return false;
    }
    isLogger() {
        if(this.isAuthenticated())
        {
            return this.authorize(PolicyTypes.ALDLogger);
        }
        return false;
    }
    hasModificationPermission():boolean{
        return this.authorize(PolicyTypes.ALDCampaignManagement);
    }
    resetProfile(accountInfo: AccountInfo | null)
    {
        this.authMsalService.instance.setActiveAccount(accountInfo);
        this._userProfile = undefined;
    }
    private userProfileFill() : ProfileType | undefined  {
        //const account = this.authMsalService.instance.getActiveAccount();
        const accounts = this.authMsalService.instance.getAllAccounts();
        if(accounts && accounts.length===1)
        {
            let account = accounts[0];
            if(account)
            {
                let profileType = new ProfileType();
                var appidToken = (account!.idTokenClaims as AppIdTokenClaims);
                profileType.givenName = account.name;
                profileType.email =appidToken?.preferred_username;
                profileType.surname =  appidToken?.name;
                let tokenClaims = account?.idTokenClaims;
                profileType.roles = tokenClaims?.roles;
                profileType.country = appidToken.ctry;
                return profileType;
            }
        }
        return undefined;
    }  
    getOwnersFilters(owners: OwnerModel[]) : Owner[] {
        let countryClaims = this.getOwnersByClaims();
        let ownersFiltered : Owner[] = [];
        if (countryClaims)
        {
            ownersFiltered = owners.filter(owner => countryClaims?.indexOf(owner.countryCode)!==-1).map(
            ownerApi => new Owner(ownerApi.countryModelName, ownerApi.countryCode)
            );
        }
        else
        {
            //Return all -> GlobalAdmin
            return owners.map(
            ownerApi => new Owner(ownerApi.countryModelName, ownerApi.countryCode));
        }
        return ownersFiltered;
    }
    getCountriesFilters(ownerId:string, countries: CountryModel[]) : Country[] {
        let ownersClaims = this.getOwnersByClaims();
        let countryRestriction : string[] = [];
        if(ownersClaims?.indexOf(ownerId)===-1)
            return [];

        let userProfile = this.userProfile;
        if(userProfile?.roles)
        {
            const cIDF = 'IDF';
            const cALDFlexCountry = 'ALDExcelBatch_';
            if(ownerId === cIDF)
            {
                if(!this.authorize(PolicyTypes.GlobalAdmin))
                {
                   
                    userProfile?.roles.forEach(element => {                
                        if(element.startsWith(cALDFlexCountry))
                        {
                            countryRestriction!.push(element.split('_')[1].toUpperCase());
                        }
                    });
                }           
            }
        }
        //With restriction, only that countries...
        if (countryRestriction?.length>0)
        {
            return countries.filter(country => countryRestriction.indexOf(country.CountryCode)!==-1).map(
            country => new Country(ownerId, country.Name,
                country.CountryCode));      
        }
        //Admin or other non ALDExcelBatchUser -> all
        else
        {
            //Return all -> GlobalAdmin
            return countries.map(
            country => new Country(ownerId, country.Name,
                country.CountryCode));
        }
    }
    getOwnersByClaims() : string[] | null {
        let countries : string[] = [];
            //take from settings
        let countryRoles = ['DE','CZ','SK','RET','ES','IT','GB','FR','IDF', 'ES_UAT','FR_UAT','DE_UAT','CZ_UAT','SK_UAT','RET_UAT'];
        
        let userProfile = this.userProfile;
        if(userProfile?.roles)
        {
            //Global Admin -> return empty
            if(this.authorize(PolicyTypes.GlobalAdmin))
            {
                return null;
            }  
            //Look for roles as countries
            countryRoles.forEach(role => {
            if(userProfile?.roles!.find(r => r === role))
            {
                countries.push(role);
            }
            });  
            //For each role in the user
            userProfile?.roles!.forEach(element => {
            if(element === 'ALDExcelBatch' ||
            element.startsWith('ALDExcelBatch'))
            {
                if(countries.indexOf('IDF') === -1)
                countries.push('IDF');
            }
            }); 
            if(userProfile.country !== undefined && userProfile.country!=='') {
                switch(userProfile.country.toUpperCase()){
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
    isAuthenticated():boolean
    {
        return this.userProfile!==undefined;
    }
    authorize(policy:PolicyTypes) : boolean
    {      
        let roles : string[] = [];
        let rolesAdmin : string[] = ["GlobalAdmin","ALDAdmin"];
        let rolesALDFlexBatch : string[] = ["ALDExcelBatch_ES", "ALDExcelBatch_GB", "ALDExcelBatch_PL", "ALDExcelBatch_FR", "ALDExcelBatch_BE",
        "ALDExcelBatch_DE", "ALDExcelBatch_NL", "ALDExcelBatch_IT", "ALDExcelBatch_PT", "ALDExcelBatch_DK", "ALDExcelBatch_SE", "ALDExcelBatch_FI",
        "ALDExcelBatch_AT", "ALDExcelBatch_CH", "ALDExcelBatch_HU", "ALDExcelBatch_PE", "ALDExcelBatch_GR", "ALDExcelBatch_RO", "ALDExcelBatch_BG", "ALDExcelBatch_NO", "ALDExcelBatch_TR"];
        switch(policy)
        {
            case PolicyTypes.AllALDUser:
                roles = [ "ALDReports" , "ALDUser", "ALDMarketing", "ALDRisk", "ALDStockControl", "ALDLogger", "ALDPartnerLogger", "ALDExcelBatch"];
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
                roles = [ "ALDExcelBatch"];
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
        let result:boolean = false;
        roles.forEach(rolToCheck => {
            if(this.userProfile?.roles!.indexOf(rolToCheck)!==-1)
            {
                result = true;
            }  
        });
        return result;        
    }
  }

