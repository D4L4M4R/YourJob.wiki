public static GetMetadata(field: EnumMainData): MainDataMetadata | null {
      return this.Metadata[field] || null;
   }