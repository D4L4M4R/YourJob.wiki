private refreshTimerSub: Subscription | undefined;

this.refreshTimerSub = interval(120000).subscribe(() => {
  this.refresh(); // Llama a tu método actual
});

if (this.refreshTimerSub) {
  this.refreshTimerSub.unsubscribe();
}
