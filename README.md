Code and derived data for "Niche conservatism and habitat suitability determine potential non-native bird assemblages in protected areas"

## Summary
Biodiversity contributes to ecosystem functioning and the ecosystem services that support human well-being, yet is increasingly threatened by biological invasions. Protected areas play an essential role in safeguarding biodiversity and ecosystem functioning and in buffering the effects of global change. However, non-native species particularly threaten protected areas. Understanding species distributions, range expansion, and ecological impacts of non-native species is crucial for developing effective management strategies and targeted monitoring efforts and for mitigating effects on native wildlife, ecosystems, and protected areas.
To address this, we aimed (1) to assess the niche dynamics of the non-native bird assemblage, (2) to determine habitat suitability, and (3) to assess which protected areas contain suitable habitat and recorded occurrences. We used the non-native bird assemblage in Chile because Chile's pronounced latitudinal environmental gradients, together with spatial differences in human activities and land use, may influence the establishment and subsequent spread of introduced species.
Using niche modelling, species distribution modelling, and protected area exposure assessment, we found that most non-native bird species conserved their climatic niche, that predicted suitable habitat extended beyond currently occupied areas but that this varied by species, and that particularly the protected areas in the central region show the highest exposure to non-native birds. The central region is considered a biodiversity hotspot, and therefore we suggest that this area should receive most monitoring effort. Furthermore, to properly inform management and conservation decisions, more research is needed to assess the economic and ecological effects of these non-native birds in Chile. 

## Contents
The 'scripts' folder contains all the R code to reproduce the results. The 'data' folder contains the derived data. Large raster files are deposited on Zenodo. 

## Data availability
The eBird Basic Dataset (Sullivan et al. 2009, 2014) is publicly available at https://ebird.org/data/download after free registration and approval of an access request (accessed June 2026). We used records from 2024. eBird terms of use do not permit redistribution of the raw data. Instead, we provide the species lists and filter settings in Table SM1.
We downloaded bioclimatic variables from CHELSA v1.2 (Karger et al. 2017, 2021; https://doi.org/10.16904/envidat.228.v2.1), grassland cover from ESA WorldCover (Zanaga et al. 2021; https://esa-worldcover.org), and Global human footprint for 2024 from (Mu et al. 2021; https://doi.org/10.6084/m9.figshare.16571064.v8). Native-range polygons are from BirdLife International and Handbook of the Birds of the World (2025), and first-introduction years are from the FirstRecords database (Seebens and Renard Truong 2026). All predictor layers are public.
The ODMAP protocol is provided in Supplementary Information.

## License
Code: MIT. Derived data and figures: CC BY 4.0.

## Session info
R version 4.6.0 (2026-04-24 ucrt)
Platform: x86_64-w64-mingw32/x64
Running under: Windows 11 x64 (build 26300)

Matrix products: default
  LAPACK version 3.12.1

locale:
[1] LC_COLLATE=English_Canada.utf8  LC_CTYPE=English_Canada.utf8    LC_MONETARY=English_Canada.utf8
[4] LC_NUMERIC=C                    LC_TIME=English_Canada.utf8    

time zone: America/Santiago
tzcode source: internal

attached base packages:
[1] grid      stats     graphics  grDevices utils     datasets  methods   base     

other attached packages:
 [1] rnaturalearth_1.2.0  rphylopic_1.6.0      scales_1.4.0         ENMeval_2.0.6       
 [5] patchwork_1.3.2      ggspatial_1.1.10     tidyterra_1.1.0      viridis_0.6.5       
 [9] pROC_1.19.0.1        randomForest_4.7-1.2 maxnet_0.1.4         gbm_2.2.3           
[13] mgcv_1.9-4           nlme_3.1-169         rpart_4.1.27         nnet_7.3-20         
[17] biomod2_4.3-4-7      spThin_0.2.0         knitr_1.51           fields_17.3         
[21] RColorBrewer_1.1-3   viridisLite_0.4.3    spam_2.11-4          ecospat_4.1.3       
[25] ade4_1.7-24          dggridR_3.1.1        forcats_1.0.1        purrr_1.2.2         
[29] tibble_3.3.1         tidyverse_2.0.0      dismo_1.3-16         raster_3.6-32       
[33] sp_2.2-3             terra_1.9-11         hms_1.1.4            tidyr_1.3.2         
[37] stringr_1.6.0        job_0.3.1            sf_1.1-0             readr_2.2.0         
[41] lubridate_1.9.5      gridExtra_2.3        ggplot2_4.0.3        dplyr_1.2.1         
[45] auk_0.9.1           

loaded via a namespace (and not attached):
 [1] jsonlite_2.0.0         rstudioapi_0.18.0      wk_0.9.5               magrittr_2.0.5        
 [5] farver_2.1.2           rmarkdown_2.31         vctrs_0.7.3            memoise_2.0.1         
 [9] base64enc_0.1-6        rstatix_0.7.3          htmltools_0.5.9        curl_7.1.0            
[13] broom_1.0.12           cellranger_1.1.0       s2_1.1.9               Formula_1.2-5         
[17] KernSmooth_2.23-26     plyr_1.8.9             cachem_1.1.0           conflicted_1.2.0      
[21] lifecycle_1.0.5        iterators_1.0.14       pkgconfig_2.0.3        Matrix_1.7-5          
[25] R6_2.6.1               fastmap_1.2.0          collapse_2.1.7         digest_0.6.39         
[29] rsvg_2.7.0             reshape_0.8.10         ggpubr_0.6.3           yardstick_1.4.0       
[33] timechange_0.4.0       httr_1.4.8             abind_1.4-8            compiler_4.6.0        
[37] proxy_0.4-29           withr_3.0.3            S7_0.2.2               backports_1.5.1       
[41] carData_3.0-6          DBI_1.3.0              maps_3.4.3             ggsignif_0.6.4        
[45] blockCV_4.0-1          MASS_7.3-65            classInt_0.4-11        tools_4.6.0           
[49] units_1.0-1            otel_0.2.0             ape_5.8-1              glue_1.8.1            
[53] reshape2_1.4.5         generics_0.1.4         predicts_0.2-2         gtable_0.3.6          
[57] tzdb_0.5.0             class_7.3-23           car_3.1-5              foreach_1.5.2         
[61] pillar_1.11.1          splines_4.6.0          lattice_0.22-9         survival_3.8-6        
[65] tidyselect_1.2.1       pbapply_1.7-4          grImport2_0.3-3        xfun_0.57             
[69] stringi_1.8.7          yaml_2.3.12            evaluate_1.0.5         codetools_0.2-20      
[73] cli_3.6.6              usdm_2.1-7             Rcpp_1.1.1-1.1         readxl_1.4.5          
[77] PresenceAbsence_1.1.11 png_0.1-9              XML_3.99-0.23          parallel_4.6.0        
[81] dotCall64_1.2          jpeg_0.1-11            e1071_1.7-17           rlang_1.2.0     
