buildRestriction(
  code: number | undefined = undefined,
  name: string = '',
  required: boolean = false,
  customAttributes: string[] = []
): FormGroup {
  return this.fb.group({
    code: [code],
    name: [name, Validators.required],
    required,
    customAttributes: [customAttributes]
  });
}
