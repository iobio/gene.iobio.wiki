## Advanced Mode

![component_hierarch_advanced_interface](https://github.com/iobio/gene.iobio/assets/8420103/22a08af6-1dbd-4833-9b8e-06b51428e770)


* ## GeneHome
  * ### <a id="navigation">Navigation
    
    <img width="1430" alt="navigation" src="https://github.com/iobio/gene.iobio/assets/8420103/6e0b28bc-0ad6-4981-a160-81fd3d067973">

    * TypeAhead (gene search)

      <img width="200" alt="typeahead" src="https://github.com/iobio/gene.iobio/assets/8420103/46d16e14-5b7b-421c-a23a-45b2a011c630">

    * GenesMenu (copy/paste multiple genes)
    
      <img width="300" alt="genes_menu" src="https://github.com/iobio/gene.iobio/assets/8420103/0f16ff99-9f26-419a-bc97-4afda264c927">

    * PhenotypeSearch

      <img width="400" alt="phenotype_search" src="https://github.com/iobio/gene.iobio/assets/8420103/3818da70-99bc-4dfb-b993-720bd530b6f1">

    * ### <a id="files-dialog">FilesDialog

       <img width="700" alt="files_dialog" src="https://github.com/iobio/gene.iobio/assets/8420103/68ca6471-3248-4aa4-a7f0-8ed35bdf2161">

      * SampleData
        * SampleDataFile (variants)
        * SampleDataFile (alignments)

    * SaveAnalysisButton (only shows when launched from Mosaic)  
    * ImportVariants
    * ExportVariants
    * SettingsDialog
      
      <img width="180" alt="settings" src="https://github.com/iobio/gene.iobio/assets/8420103/db415112-6503-449c-9d0c-c73afd474205">

    * Dialogs for disclaimer, terms of service, publications, citations
    * NavigationDrawer (left side panel, tabs)
      * ### <a id="genes-panel">GenesPanel

        **_NOTE: A GeneBadge is created for each DangerSummary_**

        <img width="317" alt="genes_panel" src="https://github.com/iobio/gene.iobio/assets/8420103/8d2a485c-8d1b-4e0c-96da-7738315ab570">

      * ### <a id="flagged-variants-card">FlaggedVariantsCard

         **_NOTE: Each entry in the expansion panel represents a flagged variant. The flagged variants are organized by Filter -> Gene ->      Variant in CohortModel.organizeVariantsByFilterAndGene()._**
  
         <img width="318" alt="flagged_variants" src="https://github.com/iobio/gene.iobio/assets/8420103/19f5daaf-1c36-427f-9da7-84454201943e">
        
        * FilterSettings

    * NavigationDrawer (right side panel)
      * LegendPanel

        <img width="100" alt="legend" src="https://github.com/iobio/gene.iobio/assets/8420103/c9bc78c7-1c55-45ee-8b57-5310dba0070a">

    * NavigationDrawer (right side panel)
      * AlertPanel

        <img width="250" alt="alert_panel" src="https://github.com/iobio/gene.iobio/assets/8420103/1cb8df12-a601-4af8-bba4-f25b728bbd90">

  * ### Welcome

    <img width="500" alt="welcome" src="https://github.com/iobio/gene.iobio/assets/8420103/1ec8ad15-3f3c-4f84-a401-1ec673c025b3">

  * ### <a id="main-content"></a>Main content

    * ### <a id="gene-variants-card"></a>GeneVariantsCard

      <img width="700" alt="gene_variants_panel" src="https://github.com/iobio/gene.iobio/assets/8420103/8d7e2299-1116-46b0-aa9f-cab0f047492a">

      * GeneLinksMenu
      * GeneOMIMTable
      * GenePubMedTable



    * ### <a id="transcript-card"></a>TranscriptCard

      <img width="700" alt="transcript_card" src="https://github.com/iobio/gene.iobio/assets/8420103/1a500e21-5c88-4cd9-94b2-9bf7b6bc1761">


      * TranscriptsMenu
      * GeneViz

    * ### <a id="variant-all-card"></a>VariantAllCard

      <img width="1144" alt="variant_all_card_expanded" src="https://github.com/iobio/gene.iobio/assets/8420103/76f8ca2c-bb47-4594-a580-615e1a251e2a">

         * _**NOTE: The StackedVarChartViz replaces the VariantViz view when the "Counts" radio button is selected.**_


         <img width="1144" alt="variant_all_card_clinvar_stackedbar1" src="https://github.com/iobio/gene.iobio/assets/8420103/882a5a2e-cd34-47e7-896e-23490848d1bf">
  
         * _**NOTE: The StackedVarChartViz replaces the VariantViz view when the "Counts in Exons" radio button is selected.**_
   
         <img width="1146" alt="variant_all_stackedbar2" src="https://github.com/iobio/gene.iobio/assets/8420103/9f0c651c-496d-48b1-a83b-712f033a5f5f">


      * VariantToggle (filter by inheritance)
      * VariantViz (called variants)
      * VariantViz (loaded variants)
      * DepthViz (alignment depth)
      * GeneViz (selected transcript)
      * OptionalTracksMenu
      * VariantViz (mother)
      * DepthViz (mother)
      * VariantViz (father)
      * DepthViz (father)
      * VariantViz (clinvar)
      * StackedBarChartViz (clinvar)


    * ### <a id="variant-inspect-card">VariantInspectCard

      <img width="900" alt="variant_inspect" src="https://github.com/iobio/gene.iobio/assets/8420103/aa782e5b-4627-48c1-a851-577375fac533">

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

  
   * ### VariantNotesDialog

     <img width="600" alt="variant_notes_dialog" src="https://github.com/iobio/gene.iobio/assets/8420103/66856d36-d6ae-49b8-a4e0-e0734f03839e">   

   * ### SaveAnalyisPopup (only shows when launched from Mosaic when user clicks on SaveAnalysisButton