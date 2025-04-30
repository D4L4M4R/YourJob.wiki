
  private openResumeCallApiDialog(dataFromApi: any): void {
    const resumeEntity = new ResumeApiCallsDialogEntity();

    resumeEntity.title = 'Responses returned from API';
    resumeEntity.details = Object.keys(dataFromApi).map((key) => ({
      service: key,
      status: dataFromApi[key].status as EnumStatusApiCall,
      message: dataFromApi[key].message,
    }));

    this.dialog.open(ResumeApiCallsDialogComponent, {
      data: resumeEntity
    });
  }