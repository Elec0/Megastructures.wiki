## Megastructures Config (structure.cfg)


## Structure Config (structure.cfg)
This is where all the material components for all the structures are defined.  
The format is 'stage:oreDictMaterial'=count. Examples can be viewed in the default config below.

Default values will be generated if no .cfg files are present.
```
structures {
    # Max stage of construction
    I:dysonsphere.max_stage=1

    dysonsphere {

        ##########################################################################################################
        # materials
        #--------------------------------------------------------------------------------------------------------#
        # Stage, required oreDict materials and their quantities (stageNum:oreDict = qty)
        ##########################################################################################################

        materials {
            I:"0:blockGlass"=10000000
            I:"0:blockSand"=10000000
            I:"0:ingotAluminum"=100000000
            I:"0:ingotCopper"=1000000
            I:"1:blockGlass"=2147483647
            I:"1:dustRedstone"=2147483647
            I:"1:ingotCopper"=2147483647
            I:"1:ingotIron"=2147483647
        }

    }

}
```