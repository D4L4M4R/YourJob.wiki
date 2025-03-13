app.MapGet("auth/check", async (HttpContext context) =>
{
    if (!context.User.Identity?.IsAuthenticated ?? false)
    {
        context.Response.StatusCode = StatusCodes.Status204NoContent;
        return;
    }

    context.Response.StatusCode = StatusCodes.Status200OK;
});




isUserAuthenticated(): Observable<boolean> {
    return this.http.get(`${environment.bff}auth/check`, { withCredentials: true, observe: 'response' }).pipe(
        map(response => response.status === 200),
        catchError(() => of(false))
    );
}
