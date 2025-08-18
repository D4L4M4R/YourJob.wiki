public class Image
{
    [JsonPropertyName("ref")]
    public string Ref { get; set; }

    [JsonPropertyName("hash")]
    public string Hash { get; set; }
}

public class ImageListResponse
{
    [JsonPropertyName("images")]
    public List<Image> Images { get; set; }
}
