Tengo en la clase CampaignService estos métodos:

public async Task<List<CampaignNoteDTO>> GetCampaignNotes(string campaignId, string user, bool isAdmin)
{
    List<CampaignNoteSQL> notesSQL;
    List<CampaignNoteDTO> notes = new List<CampaignNoteDTO>();

    try
    {
        notesSQL = await _campaignRepository.GetCampaignNotes(campaignId, user, isAdmin);
    }
    catch (Exception ex)
    {
        _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, errorDescription: $"Getting from SQL campaigns for home {ex.Message} {ex.InnerException?.Message}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
        throw;
    }

    if (notesSQL?.Any() ?? false)
    {
        try
        {
            notes = _mapper.Map<List<CampaignNoteDTO>>(notesSQL);
        }
        catch (AutoMapperMappingException ex)
        {
            _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Automapper : Error mapping Campaign notes list " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
            throw;
        }
        catch (Exception ex)
        {
            _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Generic : Error mapping Campaign notes list " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
            throw;
        }
    }

    return notes;
}

public async Task<CampaignNoteDTO> AddCampaignNote(string campaignId, string user, string content, bool isPersonal)
{
    CampaignNoteDTO campaignNoteDTO = null;
    CampaignNoteSQL noteSQL;

    try
    {
        noteSQL = await _campaignRepository.AddCampaignNote(campaignId, user, content, isPersonal);
    }
    catch (Exception ex)
    {
        _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, errorDescription: $"Adding new campaign note {ex.Message} {ex.InnerException?.Message}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
        throw;
    }

    if (noteSQL is not null)
    {
        try
        {
            campaignNoteDTO = _mapper.Map<CampaignNoteDTO>(noteSQL);
        }
        catch (AutoMapperMappingException ex)
        {
            _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Automapper : Error mapping Campaign notes list " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
            throw;
        }
        catch (Exception ex)
        {
            _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, receivedjson: string.Empty, errorDescription: "Generic : Error mapping Campaign notes list " + ex.Message, exceptionMessage: CustomJsonConvert.SerializeObject(ex));
            throw;
        }
    }

    return campaignNoteDTO;
}

public async Task DeleteCampaignNote(string campaignId, int id, string user, bool isAdmin)
{
    try
    {
        await _campaignRepository.DeleteCampaignNote(campaignId, id, user, isAdmin);
    }
    catch (Exception ex)
    {
        _plasmaLogger.WriteLog(string.Empty, LogCodes.Error, errorDescription: $"Adding new campaign note {ex.Message} {ex.InnerException?.Message}", exceptionMessage: CustomJsonConvert.SerializeObject(ex));
        throw;
    }
}

y en el repositorio estos:

public async Task<List<CampaignNoteSQL>> GetCampaignNotes(string campaignId, string user, bool isAdmin)
{
    using (var _dbContext = new SQLContext(connectionString))
    {
        return await GetCampaignNotesWithContext(_dbContext, campaignId, user, isAdmin);
    }
}

internal async Task<List<CampaignNoteSQL>> GetCampaignNotesWithContext(SQLContext _dbContext, string campaignId, string user, bool isAdmin)
{
    var query = _dbContext.CampaignNotes.Where(x => x.Campaign.OmegaId == campaignId);

    if (!isAdmin)
    {
        query = query.Where(x => !x.IsPersonal || (x.User == user));
    }

    return await query.ToListAsync();
}

public async Task<CampaignNoteSQL> AddCampaignNote(string campaignId, string user, string content, bool isPersonal)
{
    using (var _dbContext = new SQLContext(connectionString))
    {
        return await AddCampaignNoteWithContext(_dbContext, campaignId, user, content, isPersonal);
    }
}

public async Task<CampaignNoteSQL> AddCampaignNoteWithContext(SQLContext _dbContext, string campaignId, string user, string content, bool isPersonal)
{
    var campaign = await _dbContext.Campaigns.Include(x=> x.CampaignNotes).SingleOrDefaultAsync(x=> x.OmegaId == campaignId);

    if (campaign == null)
        throw new NotFoundException($"Campaign with Id {campaignId} not found.");

    var newNote = new CampaignNoteSQL(campaign, user, content, isPersonal);

    campaign.AddNote(newNote);

    _dbContext.SaveChanges();

    return newNote;
}

public async Task<CampaignNoteSQL> GetCampaignNote(string campaignId, int id, string user, bool isAdmin)
{
    using (var _dbContext = new SQLContext(connectionString))
    {
        return await GetCampaignNoteWithContext(_dbContext, campaignId, id, user, isAdmin);
    }
}

internal async Task<CampaignNoteSQL> GetCampaignNoteWithContext(SQLContext _dbContext, string campaignId, int id, string user, bool isAdmin)
{
    if (string.IsNullOrEmpty(campaignId))
        throw new ArgumentNullException(nameof(campaignId));

    if (id <= 0)
        throw new ArgumentNullException(nameof(id));

    var query = _dbContext.CampaignNotes.Where(x => x.Campaign.OmegaId == campaignId && x.Id == id);

    if (!isAdmin)
    {
        query = query.Where(x => x.User == user);
    }

    return await query.SingleOrDefaultAsync();
}

public async Task UpdateCampaignNote(CampaignNoteSQL campaignNote, string user, bool isAdmin)
{
    using (var _dbContext = new SQLContext(connectionString))
    {
        await UpdateCampaignNoteWithContext(_dbContext, campaignNote, user, isAdmin);
    }
}

internal async Task UpdateCampaignNoteWithContext(SQLContext _dbContext, CampaignNoteSQL campaignNote, string user, bool isAdmin)
{
    if (campaignNote == null)
        throw new ArgumentNullException(nameof(campaignNote));

    var query = _dbContext.CampaignNotes.Include(x => x.Campaign).Where(x => x.Id == campaignNote.Id);

    if (!isAdmin)
    {
        query = query.Where(x => x.User == user);
    }

    var note = await query.SingleOrDefaultAsync();

    if (note is not null)
    {
        note.UpdateNoteInfo(note.Campaign, note.User, campaignNote.Content, campaignNote.IsPersonal);

        _dbContext.SaveChanges();
    }
}

public async Task DeleteCampaignNote(string campaignId, int id, string user, bool isAdmin)
{
    using (var _dbContext = new SQLContext(connectionString))
    {
        await DeleteCampaignNoteWithContext(_dbContext, campaignId, id, user, isAdmin);
    }
}

internal async Task DeleteCampaignNoteWithContext(SQLContext _dbContext, string campaignId, int id, string user, bool isAdmin)
{
    var query = _dbContext.CampaignNotes.Include(x => x.Campaign).Where(x => x.Id == id && x.Campaign.OmegaId == campaignId);

    if (!isAdmin)
    {
        query = query.Where(x => x.User == user);
    }

    var note = await query.SingleOrDefaultAsync();

    if (note is not null)
    {
        note.Campaign.DeleteNote(note);

        _dbContext.SaveChanges();
    }
}

Estoy haciendo un test L0 para este método:

[Fact]
public async Task DeleteCampaignNote_WithValidaData_ShouldDeleteNote()
{
    // Arrange	
    _campaignRepository.Setup(x => x.DeleteCampaignNote(It.IsAny<string>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<bool>()))
        .Returns(Task.CompletedTask);

    // Act
    await _campaignService.Object.DeleteCampaignNote(It.IsAny<string>(), It.IsAny<int>(), It.IsAny<string>(), It.IsAny<bool>());

    // Assert            

}

pero no sé cómo comprobar que lo hace bien, porque si mockeo el repositorio no tengo manera de comprobar que el delete lo hace bien, y estoy en una prueba L0. Qué me recomiendas?