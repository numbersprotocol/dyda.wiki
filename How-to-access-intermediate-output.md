* When: If the final output cannot satisfy you and you need to also access the intermediate output.
* Example: The output is patched numpy array but you also want the classification results


**Modify pipeline config**  
  
In order to access the intermediate output, make sure the output_type is specified in your pipeline config. Take the following pipeline config for example:  
```
"pipeline_def": [{                                                          
            "name": "data_reader",                                              
            "component": "frame_reader",                                        
            "class": "FrameReader",                                             
            "type": "normal",                                                   
            "input_type": "use_external_data"                                   
        },                                                                      
        {                                                                       
            "name": "classifier",                                               
            "component": "classifier",                                          
            "class": "ClassifierMobileNet",                                     
            "output_type": "results",                                           
            "type": "normal",                                                   
            "input_type": "use_previous_output"                                 
        },                                                                      
        {                                                                       
            "name": "image_processor",                                          
            "component": "image_processor",                                     
            "class": "PatchImageProcessor",                                     
            "type": "normal",                                                   
            "input_type": "append",                                             
            "output_type": "output_data",                                       
            "snapshot": true,                                                   
            "additional_info": {"input_data": [                                 
                ["data_reader", "output_data"],                                 
                ["classifier", "results"]                                       
            ]}                                                                  
        }                                                                       
```
The result of FrameReader cannot be accessed but ClassifierMobileNet and PatchImageProcessor. This design is to avoid consuming too much memories.  

**How to access output**

* Reference MR  
In your launcher, you can access the component output by its name:  
`print(pipeline.pipeline["classifier"]["output"])`  
This will print out the output of the component named as classifier.

**Convention**

* For final image output component, name it final_img_output.
* For final json output component, name it final_json_output.
