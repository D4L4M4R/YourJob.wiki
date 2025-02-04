Cómo puedo en un test configurar lo siguiente:

sut.Setup(p => p.ProcessImagesPhysically(It.IsAny<UpdateMarketplaceImagesCommand>(), It.IsAny<bool>())).Returns();

que llama a este método:

internal virtual protected async Task<List<Image>> ProcessImagesPhysically(UpdateMarketplaceImagesCommand command, bool updateUrl)

Para que devuelva una lista de objetos Image inicializados por defecto pero con la propiedad StatusImage=ErrorStatus?

public class Image
{
	/// <summary>
	/// Status of the Image
	/// </summary>
	[JsonProperty(PropertyName = "statusImage")]
	[DataMember(Name = "statusImage", EmitDefaultValue = false)]
	public ImageStatus StatusImage { get; set; }

}


public enum ImageStatus
{
    /// <summary>
    /// Created
    /// </summary>
    Created = 1,
    /// <summary>
    /// PreProcesed
    /// </summary>
    PreProcesed = 2,
    /// <summary>
    /// SavedBlobStorage
    /// </summary>
    SavedBlobStorage = 3,
    /// <summary>
    /// Resized
    /// </summary>
    Resized = 4,
    /// <summary>
    /// Validated
    /// </summary>
    Validated = 5,
    /// <summary>
    /// PublishingPendingToProcess
    /// </summary>
    PublishingPendingToProcess = 6,
    /// <summary>
    /// PublishingProcessed
    /// </summary>
    PublishingProcessed = 7,
    /// <summary>
    /// Published
    /// </summary>
    Published = 8,
    /// <summary>
    /// PublishingError
    /// </summary>
    PublishingError = 9,
    /// <summary>
    /// ErrorStatus
    /// </summary>
    ErrorStatus = 999
} 