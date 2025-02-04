Tengo este código en el Handler:

List<ImageCommand> imagesCommand = null;
List<ImageCommand> otherImagesCommand = null;
try
{
    imagesCommand = command.Images.Images?.Count > 0 ? _mapper.Map<List<ImageCommand>>(command.Images.Images) : null;
    otherImagesCommand = command.Images.OtherImages?.Count > 0 ? _mapper.Map<List<ImageCommand>>(command.Images.OtherImages) : null;
}
catch (Exception ex)
{
    _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Generic : Error mapping images " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
    throw;
}


Y estoy haciendo un test que tiene esto:

List<ImageCommand> imagesCommand = new();
List<ImageCommand> otherImagesCommand = new();

foreach(var img in imageModelModificationDTO.Images)
{
    imagesCommand.Add(new ImageCommand { 
        CountryImageId = img.CountryImageId,
        Description = img.Description,
        Tags = img.Tags,
        UrlCountry = img.UrlCountry,
        View = img.View
    });
}

foreach(var img in imageModelModificationDTO.OtherImages)
{
    otherImagesCommand.Add(new ImageCommand { 
        CountryImageId = img.CountryImageId,
        Description = img.Description,
        Tags = img.Tags,
        UrlCountry = img.UrlCountry,
        View = img.View
    });
}

Cómo puedo hacer para configurar que cuando llame la primera vez al _mapper (en esta línea):

imagesCommand = command.Images.Images?.Count > 0 ? _mapper.Map<List<ImageCommand>>(command.Images.Images) : null;

Devuelva esta configuración:

_mapper.Setup(x => x.Map<List<ImageCommand>>(It.IsAny<List<ImageModelCreationDTO>>())).Returns(imagesCommand);

Y la segunda vez (en esta línea):

otherImagesCommand = command.Images.OtherImages?.Count > 0 ? _mapper.Map<List<ImageCommand>>(command.Images.OtherImages) : null;

Devuelva esta configuración:

_mapper.Setup(x => x.Map<List<ImageCommand>>(It.IsAny<List<ImageModelCreationDTO>>())).Returns(otherImagesCommand);