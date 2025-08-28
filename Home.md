Tengo estas entidades, así que he usado las mías en vez de los Dto que me has pasado tú:

using System.Collections.Generic;

namespace Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Models
{
    /// <summary>
    /// Brand
    /// </summary>
    public class Make
    {
        public int Id { get; set; }
        public string Name { get; set; }
        public List<Model> Models { get; set; }
    }

    public class Model
    {
        public int Id { get; set; }
        public string Name { get; set; }
    }
}


Y me da este error:

  Message: 
Failed to deserialize payload. Error: The JSON value could not be converted to System.Collections.Generic.List`1[Ald.Omega.Dispatcher.MarketplaceConnectors.Autoscout.Models.Make]. Path: $ | LineNumber: 0 | BytePositionInLine: 1.
Payload (first 500 chars): {"makes":[{"id":14,"name":"Alpina","vehicleTypes":["C"],"models":[{"id":15130,"name":"B3","vehicleType":"C"},{"id":15131,"name":"B10","vehicleType":"C"},{"id":15132,"name":"B12","vehicleType":"C"},{"id":15682,"name":"B6","vehicleType":"C"},{"id":15711,"name":"B8","vehicleType":"C"},{"id":16435,"name":"D10","vehicleType":"C"},{"id":18346,"name":"B7","vehicleType":"C"},{"id":18544,"name":"Roadster S","vehicleType":"C"},{"id":18601,"name":"B5","vehicleType":"C"},{"id":18717,"name":"D3","vehicleType

  Stack Trace: 
ModelsServiceTest_L2.GetMakes_DeDE_ForMakeId14_ShouldReturnAtLeastOneMakeAndModel() line 43
--- End of stack trace from previous location ---