private removeCurrentBreadcrumb(): void {
  // hack to pass the validation instanceof in the service
  const fakeBreadcrumbComponent = { __proto__: BreadcrumbComponent.prototype };
  this.breadcrumbService.goBack(fakeBreadcrumbComponent);
}
