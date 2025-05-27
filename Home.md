import { ActivatedRoute } from '@angular/router';

constructor(private route: ActivatedRoute) {}

ngOnInit(): void {
  this.route.parent?.params.subscribe(params => {
    const campaignId = params['id'];
    console.log('Campaign ID:', campaignId);
  });
}
