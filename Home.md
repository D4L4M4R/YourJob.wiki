public removeLastEntry(): void {
  if (this.breadcrumb.length > 0) {
    this.breadcrumb.pop();
    if (this.breadcrumb.length === 0) {
      this.clear();
    } else {
      this.setBreadcrumbIntoSessionStorage(this.breadcrumb);
    }
  }
}
