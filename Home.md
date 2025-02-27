export abstract class ComponentBase {
  
  protected handleApiResponse(
    data: any, 
    mainForm: FormGroup, 
    context: string,
    markAsPristine: boolean = true
  ): boolean {
    let reload = false;

    if (data) {
      if (CallAPIResult.isCallAPIResult(data)) {
        if (data.message) {
          this.openDialog(data.message);
        } else {
          this.openDialog(`Error calling to update ${context}: ${data.status}`);
        }
      } else if (typeof data === 'string') {
        this.openDialog('Information sent correctly. ' + data);
        if (markAsPristine) {
          mainForm.markAsPristine();
        }
        reload = true;
      }
    } else {
      this.openDialog('Information sent correctly. With no changes');
      if (markAsPristine) {
        mainForm.markAsPristine();
      }
      reload = true;
    }

    return reload;
  }

  protected openDialog(message: string): void {
    console.log('Dialog: ' + message);
    // Aquí iría la implementación real para abrir un diálogo en la UI
  }
}
