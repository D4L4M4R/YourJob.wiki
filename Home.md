En este test:

[Fact]
public void MapImageData_WhenInvalidView_ThrowsException()
{
    // Arrange
    var image = new Image { View = "invalid-view" };

    // Act
    Action act = () => _campaignImagesService.Object.MapImageData(image);

    // Assert
    act.Should().Throw<NotImplementedException>();
}

Me da este error:

Message: 
  Expected a <System.NotImplementedException> to be thrown, but no exception was thrown.


Te paso la clase ViewTypeEnum:

using System;

namespace Ald.Omega.Dispatcher.Domain.Enums
{
    /// <summary>
    /// Email Types 
    /// </summary>
    public class ViewTypeEnum
    {
        /// <summary>
        /// Front angle
        /// </summary>
        public static ViewTypeEnum FrontAngle = new ViewTypeEnum("FrontAngle", 1);
        /// <summary>
        /// Full front
        /// </summary>
        public static ViewTypeEnum FullFront = new ViewTypeEnum("FullFront", 2);
        /// <summary>
        /// FullBack
        /// </summary>
        public static ViewTypeEnum FullBack = new ViewTypeEnum("FullBack", 3);
        /// <summary>
        /// Side profile
        /// </summary>
        public static ViewTypeEnum SideProfile = new ViewTypeEnum("SideProfile", 4);
        /// <summary>
        /// Dashboard photo
        /// </summary>
        public static ViewTypeEnum DashboardPhoto = new ViewTypeEnum("DashboardPhoto", 5);
        /// <summary>
        /// Front seats
        /// </summary>
        public static ViewTypeEnum FrontSeats = new ViewTypeEnum("FrontSeats", 6);
        /// <summary>
        /// Rear seats
        /// </summary>
        public static ViewTypeEnum RearSeats = new ViewTypeEnum("RearSeats", 7);
        /// <summary>
        /// Boot open
        /// </summary>
        public static ViewTypeEnum BootOpen = new ViewTypeEnum("BootOpen", 8);
        /// <summary>
        /// Special feature
        /// </summary>
        public static ViewTypeEnum SpecialFeature = new ViewTypeEnum("SpecialFeature", 9);
        /// <summary>
        /// Other
        /// </summary>
        public static ViewTypeEnum Other = new ViewTypeEnum("Other", 10);
        /// <summary>
        /// Customized buyer image
        /// </summary>
        public static ViewTypeEnum CustomizedBuyerImage = new ViewTypeEnum("CustomizedBuyerImage", 11);
        /// <summary>
        /// Energy efficiency image
        /// </summary>
        public static ViewTypeEnum EnergyEfficiencyImage = new ViewTypeEnum("EnergyEfficiencyImage", 12);
        /// <summary>
        /// Product efficiency image
        /// </summary>
        public static ViewTypeEnum ProductEfficiencyImage = new ViewTypeEnum("ProductEfficiencyImage", 13);
        
        /// <summary>
        /// Description of the entity
        /// </summary>
        public string Description { get; private set; }
        /// <summary>
        /// Code of the entity
        /// </summary>
        public int Code { get; private set; }

        protected ViewTypeEnum()
        {
        }
        private ViewTypeEnum(string description, int code) :this()
        {
            Description = description;
            Code = code;            
        }

        /// <summary>
        /// Gets ViewTypeEnum by code
        /// </summary>
        /// <param name="code"></param>
        /// <returns></returns>
        public static ViewTypeEnum New(int code)
        {
            switch (code)
            {
                case 1: return FrontAngle;
                case 2: return FullFront;
                case 3: return FullBack;
                case 4: return SideProfile;
                case 5: return DashboardPhoto;
                case 6: return FrontSeats;
                case 7: return RearSeats;
                case 8: return BootOpen;
                case 9: return SpecialFeature;
                case 10: return Other;
                case 11: return CustomizedBuyerImage;
                case 12: return EnergyEfficiencyImage;
                case 13: return ProductEfficiencyImage;
                default: return FullBack;
            }
        }
        /// <summary>
        /// Gets ViewTypeEnum by description
        /// </summary>
        /// <param name="description"></param>
        /// <returns></returns>
        public static ViewTypeEnum New(string description)
        {
            switch (description)
            {
                case "FrontAngle": return FrontAngle;
                case "FullFront": return FullFront;
                case "FullBack": return FullBack;
                case "SideProfile": return SideProfile;
                case "DashboardPhoto": return DashboardPhoto;
                case "FrontSeats": return FrontSeats;
                case "RearSeats": return RearSeats;
                case "BootOpen": return BootOpen;
                case "SpecialFeature": return SpecialFeature;
                case "Other": return Other;
                case "CustomizedBuyerImage": return CustomizedBuyerImage;
                case "EnergyEfficiencyImage": return EnergyEfficiencyImage;
                case "ProductEfficiencyImage": return ProductEfficiencyImage;
                default: return FullBack;
            }
        }

        public override string ToString()
        {
            return Description;
        }
        public override bool Equals(object obj)
        {
            if (!(obj is ViewTypeEnum other))
                return false;

            if (ReferenceEquals(this, other))
                return true;

            if (GetRealType() != other.GetRealType())
                return false;

            if (Code == 0 || other.Code == 0)
                return false;

            return Code == other.Code;
        }

        public static bool operator ==(ViewTypeEnum a, ViewTypeEnum b)
        {
            if (a is null && b is null)
                return true;

            if (a is null || b is null)
                return false;

            return a.Equals(b);
        }

        public static bool operator !=(ViewTypeEnum a, ViewTypeEnum b)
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
