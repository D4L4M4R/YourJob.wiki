export enum EnumOrderStatus {
	"",
   "preprocessed",
   "reading-customized-info",
   "processed",
   "validated",
   "open",
   "creditrisk-initiated",
   "in-analysis",
   "waiting-for-customer",
   "accepted",
   "denied",
   "pending-signature",
   "signed",
   "approved-by-country",
   "confirmed-to-customer",
   "delivery-date-confirmed",
   "delivered",
   "cancelled-after-dispatched",
   "return-requested",
   "return-request-informed",
   "collected",
   "refunded",
   "returned",
   "rejected-by-marketplace",
   "rejected-by-customer",
   "rejected-by-time",
   "rejected-by-ald",
   "rejected-by-no-stock",
   "rejected-by-requested",
   "warning-time-is-over",
   "error"
}

export class OrderStatus
{  
	public GetIsCanceled():boolean{
		return this.IsCanceled;
	}
	constructor(
		public Description: string='',
		public PreviousStatus: string[] = [],      
		public IsSigned: boolean = false,
		public AllowedToCancel: boolean = true,
		public IsCanceled: boolean = false) { }

		public static ReadingCustomizedInfo: OrderStatus = new OrderStatus("reading-customized-info");
		public static PreProcessed: OrderStatus = new OrderStatus("preprocessed");
		public static Processed: OrderStatus = new OrderStatus("processed");
		public static Validated: OrderStatus = new OrderStatus("validated", ["processed"]);
		public static Open: OrderStatus = new OrderStatus("open", ["validated"] );
		public static CreditRiskInitiated: OrderStatus = new OrderStatus("creditrisk-initiated", ["open"]);
		public static InAnalysisCRA: OrderStatus = new OrderStatus("in-analysis", ["creditrisk-initiated","waiting-for-customer"]);
		public static WaitingForCustomer: OrderStatus= new OrderStatus("waiting-for-customer", ["in-analysis"]);
		public static AcceptedCRA: OrderStatus = new OrderStatus("accepted",["creditrisk-initiated", "in-analysis", "waiting-for-customer"]);
		public static DeniedCRA: OrderStatus = new OrderStatus("denied", ["creditrisk-initiated", "in-analysis", "waiting-for-customer"] , false, false, true);
		public static PendingSignature: OrderStatus = new OrderStatus("pending-signature",["accepted"]);
		public static Signed: OrderStatus = new OrderStatus("signed", ["pending-signature"] , true);
		public static ApprovedByCountry: OrderStatus = new OrderStatus("approved-by-country", ["signed"] , true);
		public static ConfirmedToCustomer: OrderStatus = new OrderStatus("confirmed-to-customer", ["approved-by-country"], true, false);
		public static DeliveryDateConfirmed: OrderStatus = new OrderStatus("delivery-date-confirmed", ["confirmed-to-customer"], true, false);
		public static Delivered: OrderStatus = new OrderStatus("delivered", ["delivery-date-confirmed"], true, false);

		public static CancelledAfterDispatched: OrderStatus = new OrderStatus("cancelled-after-dispatched", ["confirmed-to-customer", "delivery-date-confirmed", "delivered"], true,false,true);

		public static ReturnRequested: OrderStatus = new OrderStatus("return-requested", ["delivered", "return-request-informed"], true, false,true);
		public static ReturnRequestInformed: OrderStatus = new OrderStatus("return-request-informed", ["return-requested"], true, false, true);
		public static ReturnedCarCollected: OrderStatus = new OrderStatus("collected", ["return-request-informed"], true, false, true);
		public static Refunded: OrderStatus = new OrderStatus("refunded", ["collected", "cancelled-after-dispatched"], true,false,true);

		public static WarningTimeIsOver: OrderStatus = new OrderStatus("warning-time-is-over",[], true,false,true);
		public static Error: OrderStatus = new OrderStatus("error");
		public static RejectedbyMarketplace: OrderStatus = new OrderStatus("rejected-by-marketplace", [], false, false, true);
		public static RejectedbyCustomer: OrderStatus = new OrderStatus("rejected-by-customer",[], false, false, true);
		public static RejectedbyTime: OrderStatus = new OrderStatus("rejected-by-time",[], false, false, true);
		public static RejectedbyALD: OrderStatus = new OrderStatus("rejected-by-ald",[], false, false, true);
		public static RejectedByNoStock: OrderStatus = new OrderStatus("rejected-by-no-stock",[], false, false, true);
		// To request a order cancelation
		public static CancellationRequested: OrderStatus = new OrderStatus("cancellation-requested");
		// The car has beed returned to ALD
		public static Returned: OrderStatus = new OrderStatus("returned", ["delivered"], true);

	public static New(code:string =''): OrderStatus | null
	{
		switch (code)
		{
			case "ReadingCustomizedInfo":
			case "reading-customized-info":
				return OrderStatus.ReadingCustomizedInfo;
			case "preprocessed":
			case "PreProcessed":
				return OrderStatus.PreProcessed;
			case "processed":
			case "Processed":
				return OrderStatus.Processed;
			case "Validated":
			case "validated":
				return OrderStatus.Validated;
			case "open":
			case "Open":
				return OrderStatus.Open;
			case "CreditRiskInitiated":
			case "creditrisk-initiated":
				return OrderStatus.CreditRiskInitiated;
			case "in-analysis":
			case "InAnalysisCRA":
				return OrderStatus.InAnalysisCRA;
			case "waiting-for-customer":
			case "WaitingForCustomer":
				return OrderStatus.WaitingForCustomer;
			case "accepted":
			case "AcceptedCRA":
				return OrderStatus.AcceptedCRA;
			case "denied":
			case "DeniedCRA":
				return OrderStatus.DeniedCRA;
			case "pending-signature":
			case "PendingSignature":
				return OrderStatus.PendingSignature;
			case "signed":
			case "Signed":
				return OrderStatus.Signed;
			case "ApprovedByCountry":
			case "approved-by-country":
				return OrderStatus.ApprovedByCountry;
			case "ConfirmedToCustomer":
			case "confirmed-to-customer":
				return OrderStatus.ConfirmedToCustomer;
			case "DeliveryDateConfirmed":
			case "delivery-date-confirmed":
				return OrderStatus.DeliveryDateConfirmed;
			case "delivered":
			case "Delivered":
				return OrderStatus.Delivered;
			case "CancelledAfterDelivery":
			case "CancelledAfterDispatched":
			case "cancelled-after-dispatched":
				return OrderStatus.CancelledAfterDispatched;
			case "ReturnRequested":
			case "return-requested":
				return OrderStatus.ReturnRequested;
			case "ReturnRequestInformed":
			case "return-request-informed":
				return OrderStatus.ReturnRequestInformed;
			case "ReturnedCarCollected":
			case "collected":
				return OrderStatus.ReturnedCarCollected;
			case "Refunded":
			case "refunded":
				return OrderStatus.Refunded;
			case "rejected-by-marketplace":
			case "RejectedbyMarketplace":
				return OrderStatus.RejectedbyMarketplace;
			case "rejected-by-customer":
			case "RejectedbyCustomer":
				return OrderStatus.RejectedbyCustomer;
			case "rejected-by-time":
			case "RejectedbyTime":
				return OrderStatus.RejectedbyTime;
			case "rejected-by-ald":
			case "RejectedbyALD":
				return OrderStatus.RejectedbyALD;
			case "rejected-by-no-stock":
			case "RejectedByNoStock":
				return OrderStatus.RejectedByNoStock;
			case "cancellation-requested":
			case "CancellationRequested":
				return OrderStatus.CancellationRequested;
			case "warning-time-is-over":
			case "WarningTimeIsOver":
				return OrderStatus.WarningTimeIsOver;
			case "returned":
				return OrderStatus.Returned;								
			case "Error":
			case "error":
				return OrderStatus.Error;
			default:
				return null;
		}
	}

	public static CurrentOrderStatusValues() : OrderStatus[]
	{
		var result: OrderStatus[] = [];

		result.push(OrderStatus.ReadingCustomizedInfo);
		result.push(OrderStatus.PreProcessed);
		result.push(OrderStatus.Processed);
		result.push(OrderStatus.Validated);
		result.push(OrderStatus.Open);
		result.push(OrderStatus.CreditRiskInitiated);
		result.push(OrderStatus.InAnalysisCRA);
		result.push(OrderStatus.WaitingForCustomer);
		result.push(OrderStatus.AcceptedCRA);
		result.push(OrderStatus.DeniedCRA);
		result.push(OrderStatus.PendingSignature);
		result.push(OrderStatus.Signed);
		result.push(OrderStatus.ApprovedByCountry);
		result.push(OrderStatus.ConfirmedToCustomer);
		result.push(OrderStatus.DeliveryDateConfirmed);
		result.push(OrderStatus.Delivered);
		result.push(OrderStatus.CancelledAfterDispatched);
		result.push(OrderStatus.ReturnRequested);
		result.push(OrderStatus.ReturnRequestInformed);
		result.push(OrderStatus.ReturnedCarCollected);
		result.push(OrderStatus.Refunded);
		result.push(OrderStatus.RejectedbyMarketplace);
		result.push(OrderStatus.RejectedbyCustomer);
		result.push(OrderStatus.RejectedbyTime);
		result.push(OrderStatus.RejectedbyALD);
		result.push(OrderStatus.RejectedByNoStock);
		result.push(OrderStatus.CancellationRequested);
		result.push(OrderStatus.WarningTimeIsOver);
		result.push(OrderStatus.Returned);						
		result.push(OrderStatus.Error);

		return result;
	}
	
	public static CurrentValuesByPrevious(previous: string) : string[]
	{
		var result: string[] = [];
		this.CurrentOrderStatusValues().forEach(value=> {
			if(value.PreviousStatus.length>0 && value.PreviousStatus.includes(previous)){
				result.push(value.Description);
			}
		});
		if(OrderStatus.New(previous)?.AllowedToCancel){
			result.push(OrderStatus.RejectedbyCustomer.Description);
			result.push(OrderStatus.RejectedByNoStock.Description);
			result.push(OrderStatus.RejectedbyTime.Description);
		}
		return result;
	}
}