		[Authorize]
		[HttpPost("logout")]
		public async Task<IActionResult> Logout()
		{
			//Clear the session and cookies
			await HttpContext.SignOutAsync(CookieAuthenticationDefaults.AuthenticationScheme);

			//Redirect to the identity provider's logout endpoint
			var logoutUrl = $"https://login.microsoftonline.com/{_configuration["AzureAd:TenantId"]}/oauth2/v2.0/logout?post_logout_redirect_uri=http://localhost:4200";
			return Ok(new { logoutUrl });
		}	