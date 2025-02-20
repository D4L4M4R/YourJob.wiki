const data = this.route.parent?.parent?.parent?.data ? 
                 this.route.parent.parent.parent.data : 
                 of({ resolvedData: { campaignDetail: {}, error: null } });

    this.route.paramMap.pipe(combineLatestWith(data))