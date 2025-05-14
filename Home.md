  onPatchDraft(): void {
    this.sub2 = this.campaignService.patchCampaignDraft(this.campaignDetail?.id!).subscribe(
      {
        next: () => {
          this.campaignDetail!.draft = false;
          this.openDialog("Draft published").afterClosed().subscribe(() => {
            this.breadcrumbService.onGoBack();
          });
        },
        error: (error: EntityTrackerError) => {
          let parsedError = this.parseModelStateErrors(error?.friendlyMessage ?? (error?.message ?? 'Some error'));
          this.openDialog(parsedError)
        }
      }
    );
  }