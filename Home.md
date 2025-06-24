using Ald.Omega.Dispatcher.Domain;
using Ald.Omega.Dispatcher.Domain.Enums;
using Ald.Omega.Dispatcher.Domain.Interfaces;
using Microsoft.Extensions.Configuration;
using System;
using System.Collections.Generic;
using System.Diagnostics.CodeAnalysis;
using System.Linq;
using static Infrastructure.InfrastructureConstants;

namespace RepositorySQLServer.Repositories
{
    /// <summary>
    /// Repository to access Images Table
    /// </summary>
    public class ImageRepository : EfRepository<ImageSQL>, IImageRepository
    {
        /// <summary>
        /// Constructor
        /// </summary>
        /// <param name="configuration"></param>
        public ImageRepository(IConfiguration configuration) : base(configuration)
        {

        }

        /// <summary>
        /// Get images by Id List
        /// </summary>
        /// <param name="imageOmegaIds"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public List<ImageSQL> GetImagesByIds(List<string> imageOmegaIds)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return GetImagesByIdsWithContext(_dbContext, imageOmegaIds);
            }
        }

        internal virtual List<ImageSQL> GetImagesByIdsWithContext(SQLContext _dbContext, List<string> imageOmegaIds)
        {
            return _dbContext.Image.Where(p => imageOmegaIds.Contains(p.ImageOmegaId)).ToList();
        }

        /// <summary>
        /// Get images by Id List
        /// </summary>
        /// <param name="OmegaId"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public ImageSQL GetImageByOmegaId(string OmegaId)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return GetImageByOmegaIdWithContext(_dbContext, OmegaId);
            }
        }

        internal virtual ImageSQL GetImageByOmegaIdWithContext(SQLContext _dbContext, string OmegaId)
        {
            return _dbContext.Image.Where(p => p.ImageOmegaId == OmegaId).FirstOrDefault();
        }

        /// <summary>
        /// Delete an image
        /// </summary>
        /// <param name="imageOmegaId"></param>
        /// <returns></returns>
        [ExcludeFromCodeCoverage]
        public bool DeleteByImageOmegaId(string imageOmegaId)
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                return DeleteByImageOmegaIdWithContext(_dbContext, imageOmegaId);
            }
        }

        internal virtual bool DeleteByImageOmegaIdWithContext(SQLContext _dbContext, string imageOmegaId)
        {
            ImageSQL image = null;

            using (var transaction = _dbContext.Database.BeginTransaction())
            {
                image = _dbContext.Image
                    .Where(p => p.ImageOmegaId == imageOmegaId).FirstOrDefault();

                if (image == null)
                {
                    transaction.Rollback();
                    return false;
                }

                _dbContext.Image.Remove(image);

                try
                {
                    _dbContext.SaveChanges();
                    transaction.Commit();
                }
                catch
                {
                    transaction.Rollback();
                    return false;
                }
            }

            return true;
        }

        /// <summary>
        /// Update Images with evolution
        /// </summary>
        /// <param name="entity"></param>
        /// <param name="source"></param>
        /// <param name="notes"></param>		
        [ExcludeFromCodeCoverage]
        public void UpdateWithEvolution(ImageSQL entity, string source = "OmegaAPI", string notes = "")
        {
            using (var _dbContext = new SQLContext(connectionString))
            {
                UpdateWithEvolutionWithContext(_dbContext, entity, source, notes);
            }
        }

        internal virtual void UpdateWithEvolutionWithContext(SQLContext _dbContext, ImageSQL entity, string source = "OmegaAPI", string notes = "")
        {
            //control what i can modify
            var imageToModify = _dbContext.Image.Single(p => p.Id == entity.Id);
            imageToModify.SetURL(entity.UrlStorage);

            EvolutionSQL evolutionObj = new EvolutionSQL(entity.Id,
                null,
                EntityTypeEnum.Image,
                ActionEvolution.Update.Description,
                DateTime.Now.ToUniversalTime(),
                source,
                notes,
                null,
                null);
            _dbContext.EntitiesEvolutions.Add(evolutionObj);
            _dbContext.SaveChanges();
        }
    }
}
