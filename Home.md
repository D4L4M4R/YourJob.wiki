using System;
using System.ComponentModel.DataAnnotations.Schema;

namespace Ald.Omega.Dispatcher.Domain.Enums
{
    /// <summary>
    /// Request Types - Associated table (insert the elemento in the related table)!!!
    /// </summary>
    public class RequestTypeEnum
    {
        /// <summary>
        /// To submit new campaigns
        /// </summary>
        public static RequestTypeEnum SubmitCampaign = new RequestTypeEnum("SubmitCampaign", 1);
        /// <summary>
        /// To change order status
        /// </summary>
        public static RequestTypeEnum ChangeOrderStatus = new RequestTypeEnum("ChangeOrderStatus", 2);
        /// <summary>
        /// To change Campaign Status request
        /// </summary>
        public static RequestTypeEnum ChangeCampaignStatus = new RequestTypeEnum("ChangeCampaignStatus", 3);
        /// <summary>
        /// Cancel Order request
        /// </summary>
        public static RequestTypeEnum CancelOrder = new RequestTypeEnum("CancelOrder", 4);
        /// <summary>
        /// To modify campaigns
        /// </summary>
        public static RequestTypeEnum ModifyCampaign = new RequestTypeEnum("ModifyCampaign", 6);
        ///// <summary>
        ///// When a new campaign is over an existing group
        ///// When a campaign is canceled
        ///// </summary>
        //ChangeStockPrice  = new RequestTypeEnum("",  7,		
        /// <summary>
        /// When we do an order adjustments
        /// </summary>
        public static RequestTypeEnum OrderAdjustments = new RequestTypeEnum("OrderAdjustments", 10);
        /// <summary>
        /// When we do a request of delete group 10/11
        /// </summary>
        public static RequestTypeEnum DeleteGroup = new RequestTypeEnum("DeleteGroup", 11);
        /// <summary>
        /// Request to submit campaign offer.
        /// </summary>
        public static RequestTypeEnum SubmitCampaignOffer = new RequestTypeEnum("SubmitCampaignOffer", 12);
        /// <summary>
        /// Request to cancel campaign offer.
        /// </summary>
        public static RequestTypeEnum SubmitCancelCampaignOffer = new RequestTypeEnum("SubmitCancelCampaignOffer", 13);
        /// <summary>
        /// Request to change campaign base price.
        /// </summary>
        public static RequestTypeEnum ChangePrice = new RequestTypeEnum("ChangePrice", 20);
        /// <summary>
        /// Campaign Reactivation
        /// </summary>
        public static RequestTypeEnum CampaignReactivation = new RequestTypeEnum("CampaignReactivation", 21);
        /// <summary>
        /// Request to submit images to Carmarketplace
        /// </summary>
        public static RequestTypeEnum UpdateImages = new RequestTypeEnum("UpdateImages", 24);
        /// <summary>
        /// Update campaign dates
        /// </summary>
        public static RequestTypeEnum UpdateDates = new RequestTypeEnum("UpdateDates", 26);
        /// <summary>
        /// Change stock increse op
        /// </summary>
        public static RequestTypeEnum ChangeStockIncrease = new RequestTypeEnum("ChangeStockIncrease", 30);
        /// <summary>
        ///Change stock decrease op
        /// </summary>
        public static RequestTypeEnum ChangeStockDecrease = new RequestTypeEnum("ChangeStockDecrease", 31);
        /// <summary>
        /// Change stock cancel order
        /// </summary>
        public static RequestTypeEnum ChangeStockCancelOrder = new RequestTypeEnum("ChangeStockCancelOrder", 32);
        /// <summary>
        /// ChangeStockNewOrder
        /// </summary>
        public static RequestTypeEnum ChangeStockNewOrder = new RequestTypeEnum("ChangeStockNewOrder", 33);
        /// <summary>
        /// Cancel Campaign
        /// </summary>
        public static RequestTypeEnum CancelCampaign = new RequestTypeEnum("CancelCampaign", 34);
        /// <summary>
        /// Campaign close operation
        /// </summary>
        public static RequestTypeEnum CampaignCloseOperation = new RequestTypeEnum("CampaignCloseOperation", 35);
        /// <summary>
        /// Change stock new reservation
        /// </summary>
        public static RequestTypeEnum ChangeStockNewReservation = new RequestTypeEnum("ChangeStockNewReservation", 36, true);
        /// <summary>
        /// Change stock cancel reservation
        /// </summary>
        public static RequestTypeEnum ChangeStockCancelReservation = new RequestTypeEnum("ChangeStockCancelReservation", 37, true);
        

        /// <summary>
        /// Description of the entity
        /// </summary>
        public string Description { get; set; }
        /// <summary>
        /// Code of the entity
        /// </summary>
        public int Code { get; set; }
        // Should get reservation id
        [NotMapped]
        public bool GetReservationId { get; set; }
        protected RequestTypeEnum()
        {
        }
        private RequestTypeEnum(string description, int code, bool getReservationId = false) : this()
        {
            Description = description;
            Code = code;
            GetReservationId = getReservationId;
        }
        /// <summary>
        /// To create new EntityTypeEnum
        /// </summary>
        /// <param name="code"></param>
        /// <returns></returns>
        public static RequestTypeEnum New(int code)
        {
            switch (code)
            {
                case 1: return SubmitCampaign;
                case 2: return ChangeOrderStatus;
                case 3: return ChangeCampaignStatus;
                case 4: return CancelOrder;
                case 6: return ModifyCampaign;
                case 10: return OrderAdjustments;
                case 11: return DeleteGroup;
                case 12: return SubmitCampaignOffer;
                case 13: return SubmitCancelCampaignOffer;
                case 20: return ChangePrice;
                case 21: return CampaignReactivation;
                case 26: return UpdateDates;
                case 30: return ChangeStockIncrease;
                case 31: return ChangeStockDecrease;
                case 32: return ChangeStockCancelOrder;
                case 33: return ChangeStockNewOrder;
                case 34: return CancelCampaign;
                case 24: return UpdateImages;
                case 35: return CampaignCloseOperation;
                case 36: return ChangeStockNewReservation;
                case 37: return ChangeStockCancelReservation;
                default: throw new NotImplementedException();
            }
        }
        public override string ToString()
        {
            return Description;
        }
        public override bool Equals(object obj)
        {
            if (!(obj is RequestTypeEnum other))
                return false;

            if (ReferenceEquals(this, other))
                return true;

            if (GetRealType() != other.GetRealType())
                return false;

            if (Code == 0 || other.Code == 0)
                return false;

            return Code == other.Code;
        }

        public static bool operator ==(RequestTypeEnum a, RequestTypeEnum b)
        {
            if (a is null && b is null)
                return true;

            if (a is null || b is null)
                return false;

            return a.Equals(b);
        }

        public static bool operator !=(RequestTypeEnum a, RequestTypeEnum b)
        {
            return !(a == b);
        }

        public override int GetHashCode()
        {
            return (GetRealType().ToString() + Code).GetHashCode();
        }

        private Type GetRealType()
        {
            Type type = GetType();

            if (type.ToString().Contains("Castle.Proxies."))
                return type.BaseType;

            return type;
        }
    }   
}
