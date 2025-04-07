friendlyRestrictionNames: { [key: string]: string } = {};

ngOnInit(): void {
  this.friendlyRestrictionNames = {};

  for (const key in EnumRestrictions) {
    if (isNaN(Number(key))) {
      this.friendlyRestrictionNames[key] = this.addSpaces(key);
    }
  }
}


private addSpaces(text: string): string {
  return text.replace(/([a-z])([A-Z])/g, '$1 $2');
}
