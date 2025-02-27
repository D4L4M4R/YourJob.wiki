MarketplaceImagesComponent:

              if (data) {
                if (CallAPIResult.isCallAPIResult(data)) {
                  if (data.message) {
                    this.openDialog(data.message);
                  } else {
                    this.openDialog(`Error calling to update images: ${data.status}`);
                  }
                } else if (typeof data === 'string') {
                  this.openDialog('Information sent correctly. ' + data);
                  this.mainForm.markAsPristine();
                  reload = true;
                }
              } else {
                this.openDialog('Information sent correctly. With no changes');
                this.mainForm.markAsPristine();
                reload = true;
              }
			  
			  
MarketplaceMetadataComponent:

          if (data) {
            if (CallAPIResult.isCallAPIResult(data)) {
              if (data.message) {
                this.openDialog(data.message);
              } else {
                this.openDialog(`Error calling to update metadata ${data.status}`);
              }
            } else if (typeof data === 'string') {
              this.openDialog('Information sent correctly. ' + data);
              this.mainForm.markAsPristine();
              reload = true;
            }
          } else {
            this.openDialog('Information sent correctly. With no changes');
            this.mainForm.markAsPristine();
            reload = true;
          }  
		  

MarketplacePricingsComponent:

            if (data) {
              if (CallAPIResult.isCallAPIResult(data)) {
                if (data.message) {
                  this.openDialog(data.message);
                } else {
                  this.openDialog(`Error calling to update pricing ${data.status}`);
                }
              } else if (typeof data === 'string') {
                this.openDialog('Information sent correctly. ' + data);
                this.mainForm.markAsPristine();
              }
            } else {
              this.openDialog('Information sent correctly. With no changes');
              this.mainForm.markAsPristine();
            }