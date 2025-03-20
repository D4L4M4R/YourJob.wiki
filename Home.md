  onCallAPI() {
    let warning: string = "";
    if (!this.correctCampaignStatus) {
      warning = "WARNING:the campaign has no the correct status";
    }
    const dialogRef = this.dialog.open(ConfirmDialogComponent, {
      width: '400px',
      data: { title: 'Confirm', message: "Are you sure to send the changes to the API?", warning: warning }
    });
    var sub2 = dialogRef.afterClosed().subscribe(result => {
      if (result) {
        this.campaignModificationFormStatusService.sendAPI();
      }
    });
  }

this.campaignDetail.draft