var allImages = new List<ImageModelCreationDTO>(
    (command.Images.Images ?? Enumerable.Empty<ImageModelCreationDTO>())
    .Concat(command.Images.OtherImages ?? Enumerable.Empty<ImageModelCreationDTO>())
);
