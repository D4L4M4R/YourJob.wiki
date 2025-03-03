import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';
import { UnauthorizedComponent } from './home/unauthorized.component';
import { AuthGuard } from './core/auth.guard';
import { SelectiveStrategy } from './core/selective-strategy.service';
import { NotFoundComponent } from './home/not-found/not-found.component';
import { AdminHomeComponent } from './admin-home/admin-home.component';

const routesEmpty: Routes = [
  { 
    path: '', component: AdminHomeComponent,
    canActivate: [AuthGuard],
  }  
];

const routesPreloaded: Routes = [  
  {
    path: 'campaigns',
    canActivate: [AuthGuard],
    data: { preload: true, roles: ['ALDUser'] },
    loadChildren: () =>
      import('./campaignsSearcher/campaignsearcher.module').then(m => m.CampaignSearcherModule)
  },
  {
    path: 'carSearcher',
    canActivate: [AuthGuard],
    data: { preload: true, roles: ['ALDUser'] },
    loadChildren: () =>
      import('./carSearcher/carSearcher.module').then(m => m.CarSearcherModule)
  },
  {
    path: 'scoreboard',
    canActivate: [AuthGuard],
    data: { preload: true, roles: ['ALDUser'] },
    loadChildren: () =>
      import('./campaignScoreboard/campaignScoreboard.module').then(m => m.CampaignScoreboardModule)
  },
  {
    path: 'orders',
    canActivate: [AuthGuard],
    data: { preload: true, roles: ['ALDUser'] },
    loadChildren: () =>
      import('./orders/orders.module').then(m => m.OrderModule)
  },
  {
    path: 'reservations',
    canActivate: [AuthGuard],
    data: { preload: true, roles: ['ALDUser'] },
    loadChildren: () =>
      import('./reservationsSearcher/reservations.module').then(m => m.ReservationsModule)
  },
  {
    path: 'specialOffersWizard',
    canActivate: [AuthGuard],
    data: { preload: true, roles: ['ALDUser'] },
    loadChildren: () =>
      import('./special-offers-wizard/special-offers-wizard.module').then(m => m.SpecialOffersWizardModule)
  },
  {
    path: 'advantageCodesSearcher',
    canActivate: [AuthGuard],
    data: { preload: true, roles: ['ALDUser'] },
    loadChildren: () =>
      import('./advantageCodesSearcher/advantage-codes-searcher.module').then(m => m.AdvantageCodesSearcherModule)
  },  
]
const routesLazyLoading: Routes = [ 
  {
    path: 'campaignModification',
    canActivate: [AuthGuard],
    data: { preload: false, roles: ['ALDUser'] },
    loadChildren: () =>
      import('./campaign-modification/campaign-modification.module').then(m => m.CampaignModificationModule)
  },  
  {
    path: 'drafts/campaignModification',
    canActivate: [AuthGuard],
    data: { preload: false, roles: ['ALDUser'] },
    loadChildren: () =>
      import('./campaign-modification/campaign-modification.module').then(m => m.CampaignModificationModule)
  },  
  {
    path: 'submissions',
    canActivate: [AuthGuard],
    data: { preload: false, roles: ['GlobalAdmin'] },
    loadChildren: () =>
      import('./Submissions/submission.module').then(m => m.SubmissionModule)
  },
  {
    path: 'emails',
    canActivate: [AuthGuard],
    data: { preload: false, roles: ['GlobalAdmin'] },
    loadChildren: () =>
      import('./emails/email.module').then(m => m.EmailModule)
  },
  {
    path: 'marketplaceDelegations',
    canActivate: [AuthGuard],
    data: { preload: false, roles: ['GlobalAdmin'] },
    loadChildren: () =>
      import('./marketplaceDelegations/marketplaceDelegations.module').then(m => m.MarketplaceDelegationsModule)
  },
  {
    path: 'owners',
    canActivate: [AuthGuard],
    data: { preload: false, roles: ['GlobalAdmin'] },
    loadChildren: () =>
      import('./owners/owner.module').then(m => m.OwnerModule)
  },
  {
    path: 'partners',
    canActivate: [AuthGuard],
    data: { preload: false, roles: ['GlobalAdmin'] },
    loadChildren: () =>
      import('./partners/partners.module').then(m => m.PartnersModule)
  },
  {
    path: 'bulkjobs',
    canActivate: [AuthGuard],
    data: { preload: false, roles: ['SpecialOffersManagement'] },
    loadChildren: () =>
      import('./bulkjobs/bulkjobs.module').then(m => m.BulkJobsModule)
  },
  {
    path: 'advantageCodes',
    canActivate: [AuthGuard],
    data: { preload: false, roles: ['SpecialOffersManagement'] },
    loadChildren: () =>
      import('./bulkjobs/advantageCode.module').then(m => m.AdvantageCodeModule)
  },
  {
    path: 'searchBulkjobs',
    canActivate: [AuthGuard],
    data: { preload: false, roles: ['SpecialOffersManagement'] },
    loadChildren: () =>
      import('./bulkjobs/searcher/search-bulkjobs.module').then(m => m.SearchBulkjobsModule)
  },
  {
    path: 'flexBatch',
    canActivate: [AuthGuard],
    data: { preload: false, roles: ['ALDFlex'] },
    loadChildren: () =>
      import('./flexBatch/flexBatch.module').then(m => m.FlexBatchModule)
  },
  {
    path: 'logs',
    canActivate: [AuthGuard],
    data: { preload: false, roles: ['Spain_Validations'] },
    loadChildren: () =>
      import('./logs/logs.module').then(m => m.LogsModule)
  },  
  {
    path: 'operationError',
    canActivate: [AuthGuard],
    data: { preload: false, roles: ['ALDPartnerLogger'] },
    loadChildren: () =>
      import('./operationError/operationError.module').then(m => m.OperationErrorModule)
  },
  {
    path: 'flatFiles',
    canActivate: [AuthGuard],
    data: { preload: false, roles: ['ALDUser'] },
    loadChildren: () =>
      import('./flatFiles/flat-files.module').then(m => m.FlatFilesModule)
  },
  {
    path: 'logErrors',
    canActivate: [AuthGuard],
    data: { preload: false, roles: ['ALDLogger'] },
    loadChildren: () =>
      import('./logs/logErrors/log-errors.module').then(m => m.LogErrorsModule)
  },
  {
    path: 'busMessages',
    canActivate: [AuthGuard],
    data: { preload: false, roles: ['GlobalAdmin'] },
    loadChildren: () =>
      import('./busMessages/busMessages.module').then(m => m.BusMessagesModule)
  },
  {
    path: 'masterDataManagement',
    canActivate: [AuthGuard],
    data: { preload: false, roles: ['ALDMasterData'] },
    loadChildren: () =>
      import('./masterData/masterData-management/masterData-management.module').then(m => m.MasterDataManagementModule)

  },
  {
    path: 'stockReport',    
    canActivate: [AuthGuard],
    data: { preload: false, roles: ['ALDUser'] },
    loadChildren: () =>
      import('./reports/stock/stockReport.module').then(m => m.StockReportModule)

  },
  {
    path: 'logCampaign',   
    canActivate: [AuthGuard], 
    data: { preload: false, roles: ['Spain_Validations'] },
    loadChildren: () =>
      import('./logs/campaignError/log-campaign-errors.module').then(m => m.LogCampaignErrorsModule)
  },
  {
    path: 'resources',    
    canActivate: [AuthGuard],
    data: { preload: false, roles: ['GlobalAdmin'] },
    loadChildren: () =>
      import('./resources/resources.module').then(m => m.ResourcesModule)
  },
  {
    path: 'landingFaqs',   
    canActivate: [AuthGuard],
    data: { preload: false, roles: ['GlobalAdmin'] },
    loadChildren: () =>
      import('./landingFaqs/landingFaqs.module').then(m => m.LandingFaqsModule)
  }
]
const routes: Routes = [  
  { path: 'unauthorized', component: UnauthorizedComponent },
  { path: '**', component: NotFoundComponent }
];

@NgModule({
  imports: [
    RouterModule.forRoot(routesEmpty.concat(routesLazyLoading).concat(routesPreloaded).concat(routes),
      { paramsInheritanceStrategy : 'always', enableTracing: false, preloadingStrategy: SelectiveStrategy })
  ],
  exports: [RouterModule]
})
export class AppRoutingModule { }
