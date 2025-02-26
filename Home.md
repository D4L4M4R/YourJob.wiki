export class CallAPIResult {
  status: EnumStatusApiCall | undefined;
  message: string | undefined;
}

export enum EnumStatusApiCall {
    OK = "OK",
    KO = "KO",
    NoCall = "No Called"
  }