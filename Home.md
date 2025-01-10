if (config) {
    config.leaseAvailableChecked = checked;

    if (!config.availableFinanceModes) {
      config.availableFinanceModes = []; // Asegurar que existe el array
    }

    if (checked) {
      // Añadir 'lease' si no existe
      if (!config.availableFinanceModes.map(item => item.toLowerCase()).includes('lease')) {
        config.availableFinanceModes.push('lease');
      }
    } else {
      // Eliminar 'lease' si existe
      config.availableFinanceModes = config.availableFinanceModes.filter(
        item => item.toLowerCase() !== 'lease'
      );
    }
  }