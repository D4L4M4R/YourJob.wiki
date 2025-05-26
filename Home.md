        [HttpPost("Campaigns/{id}/Notes")]
        [Produces("application/json")]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
        [ProducesResponseType(StatusCodes.Status500InternalServerError)]
        [ProducesResponseType(typeof(CampaignNoteDTO), StatusCodes.Status201Created)]
        [Authorize(Policy = "Console")]
        public async Task<IActionResult> AddNote([FromRoute][Required] string id, [FromBody] CampaignNoteCreationDTO campaignNoteCreation)
        {
            if (string.IsNullOrEmpty(id) || campaignNoteCreation is null)
                return BadRequest();

            var userName = GetUserName();

            var command = new CampaignNoteCreateCommand(campaignNoteCreation.IsPersonal, campaignNoteCreation.Content, id, userName);
            var errors = await _createNotesValidator.ValidateAsync(command);

            AddErrorsToModelState(errors);

            if (!ModelState.IsValid)
            {
                return BadRequest(ModelState);
            }

            var note = await _campaignService.AddCampaignNote(id, userName, campaignNoteCreation.Content, campaignNoteCreation.IsPersonal);

            return Created(note);
        }