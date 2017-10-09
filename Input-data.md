1. Commercial fishery (1980 - present):  
    * Total annual catch
    * Age-composition 
    * CPUE  
    * Recapture data from tagged and released fish

2. ADF&G longline survey (1988 - present):  
    * Age, length, and weight composition data
    * CPUE
    * Recapture data from tagged and released fish 

ALEX query for year_srv_bio_data.csv 

    BIOLOGICAL DATA >> Age Sex Size Sampled at Sea    
      Base Table	out_g_bio_effort_age_sex_size 
      Select Clause	* 			 
     Where Clause	year BETWEEN 1988 AND 2015 AND   
                       species_code = '710' AND   
                       project_code = '03'

ALEX query for year_cpue_srv.csv

    SURVEY >> LONGLINE SURVEY - CATCH AND HOOK ACCOUNTING
      Base Table	out_g_sur_longline_hooks_catch																				
      Select Clause	*																		
      Where Clause	project_code = '03' AND year IN (1988:present)																				
      Group By Clause																					
      Order By Clause	year, project_code, trip_no,effort_no,subset_no																				
    
3. Marked fish tagged and released in the pot survey for recapture in the survey and fishery  
