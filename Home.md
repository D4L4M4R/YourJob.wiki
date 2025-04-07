https://app.pluralsight.com/ilx/video-courses/clips/e731149a-d9e8-463b-a191-43d53eda60de

https://app.pluralsight.com/library/courses/sonarqube-application-analysis/table-of-contents


public static string GenerateMockString()
{
    const string chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";
    var random = new Random();
    var suffix = new string(Enumerable.Range(0, 10)
        .Select(_ => chars[random.Next(chars.Length)]).ToArray());

    return $"Mock{suffix}";
}
