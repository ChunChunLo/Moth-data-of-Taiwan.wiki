## SDM 流程

### 01_Species data preparation  
1. Divided into All / Adult / Larva  
2. Extract data after 2010  
3. Distributed in range of TWD97_121 (120~122)  

### 02_Construct MaxEnt model  
4. Remove species less than 30 grid  
    
|Stage |     N|  
|:-----|-----:|  
|All   |   586|  
|Adult |   544|  
|Larva |    94| 
 
5. Run SDM
```
    # MaxEnt arguments
    maxent_args <- c(
        "responsecurves=false",
        "outputfiletype=asc",
        "randomseed=true",
        "askoverwrite=false",
        "randomtestpoints=20",
        "replicates=100",
        "replicatetype=subsample",
        "writebackgroundpredictions=true",
        "outputgrids=false",
        "appendtoresultsfile=true"
        )
```
