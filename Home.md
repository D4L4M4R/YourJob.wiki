  private buildRestrictionsFromMarketplaceDelegation(restrictions: Restriction[] | undefined): FormGroup[] {
    let formGroups: FormGroup[] = [];

    if (restrictions != undefined) {
      for (let restriction in restrictions) {
        formGroups.push(this.buildRestriction(restriction));
      }
    };
    return formGroups;
  }


export class Restriction {
  constructor(
    public code: number | undefined,
    public name: string,
    public required: boolean
  ) { }
}


restriction: string