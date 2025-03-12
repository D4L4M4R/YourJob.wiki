export interface ClaimsModel {
  authorityType: string;
  environment: string;
  homeAccountId: string;
  idToken: string;
  idTokenClaims: {
    aio?: string;
    aud?: string;
    ctry?: string;
    email?: string;
    exp?: string;
    iat?: string;
    iss?: string;
    name?: string;
    nbf?: string;
    nonce?: string;
    oid?: string;
    preferred_username?: string;
    rh?: string;
    roles?: string[]; // Array de roles
    sid?: string;
    sub?: string;
    tenantId?: string;
    uti?: string;
    utid?: string;
    uid?: string;
  };
  localAccountId: string;
  name: string;
  nativeAccountId?: string;
  tenantId: string;
  tenantProfiles: { [key: string]: { tenantId: string } };
  username: string;
}
