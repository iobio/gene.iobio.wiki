## Advanced Mode

![component_hierarch_advanced_interface](https://github.com/iobio/gene.iobio/assets/8420103/22a08af6-1dbd-4833-9b8e-06b51428e770)


* GeneHome
  * Navigation
    * TypeAhead (gene search)
    * GenesMenu (copy/paste multiple genes)
    
      <img width="300" alt="genes_menu" src="https://github.com/iobio/gene.iobio/assets/8420103/0f16ff99-9f26-419a-bc97-4afda264c927">

    * PhenotypeSearch

    * FilesDialog
      * SampleData
        * SampleDataFile (variants)
        * SampleDataFile (alignments)
      

       <img width="600" alt="files_dialog" src="https://github.com/iobio/gene.iobio/assets/8420103/68ca6471-3248-4aa4-a7f0-8ed35bdf2161">

    * ImportVariants
    * ExportVariants
    * SettingsDialog
    * Dialogs for disclaimer, terms of service, publications, citations
    * NavigationDrawer (left side panel, tabs)
      * GenePanel
      * FlaggedVariantsCard
    * NavigationDrawer (right side panel)
      * LegendPanel
    * NavigationDrawer (right side panel)
      * AlertPanel
  * Welcome
  * Main content
   * GeneVariantsCard
     * GeneLinksMenu
     * GeneOMIMTable
     * GenePubMedTable
   * TranscriptCard
     * TranscriptsMenu
     * GeneViz
   * VariantAllCard
     * VariantToggle (filter by inheritance)
     * VariantViz (called variants)
     * VariantViz (loaded variants)
     * BamTrack (alignment depth)
     * GeneViz (selected transcript)
     * OptionalTracksMenu
     * VariantViz (mother)
     * DepthViz (mother)
     * VariantViz (father)
     * DepthViz (father)
     * VariantViz (clinvar)
     * StackedBarChartViz (clinvar)
   * VariantInspectCard
     * VariantLinksMenu 
     * VariantAliasesMenu 
     * VariantInterpretation 
     * GeneAssociationsDialog 
     * VariantAfPopMenu 
     * VariantInspectRow 
     * VariantInspectQualityRow 
     * VariantInspectInheritanceRow 
     * DepthViz 
     * GeneViz 
     * PedigreeGenotypeViz 
     * ConservationScoresViz 
     * MultialignSeqViz
     * VariantAssessment
  * VariantNotesDialog
  * SaveAnalyisPopup
  * AppTour