It is mandatory to generate pathsets for the origin destination pairs from the day activity schedule before running short-term or mid-term. The main configuration file that is used while pathset generation is pathset-config.xml. This file is explained in detail here. 
   
While generating pathsets, the _mid_term_run_mode_ value in _simrun_MidTerm.xml_ file should be set to "withinday" as follows.   
   
`<mid_term_run_mode value="withinday"/>` 
  
Now, Lets look into the pathset-config.xml file. This file corresponds to pathset generation and routechoice configuration settings. 