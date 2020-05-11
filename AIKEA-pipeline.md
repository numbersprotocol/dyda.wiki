This page provides intructions for users who wants to customize AIKEA pipeline. The pipeline config can be found in [object_detection_and_tracking_aikea_high.config](https://gitlab.com/DT42/numbers/dyda/-/blob/develop/dyda/pipelines/configs/aikea/object_detection_and_tracking_aikea_high.config), 
[object_detection_and_tracking_aikea_medium.config](https://gitlab.com/DT42/numbers/dyda/-/blob/develop/dyda/pipelines/configs/aikea/object_detection_and_tracking_aikea_medium.config), and [object_detection_and_tracking_aikea_low.config](https://gitlab.com/DT42/numbers/dyda/-/blob/develop/dyda/pipelines/configs/aikea/object_detection_and_tracking_aikea_low.config). 

The choice depends on which alert level you choose during the initial settings for AIKEA. You may check `/etc/dyda/pipelines/configs/object_detection_and_tracking_aikea.config` in the AIKEA system to know which config the system is currently using.

If you compare these three configs, you may find that they look very similar. The only differences are that some values of `dyda_config` sessions of certain "components" are different. `dyda_config` session of each component determine the parameters used by the component. In the following, we will explore some interesting dyda components and its parameters in the `dyda_config`.

### data_rotater component

|  dyda config | type | default value | range | description |
|---|---|---|---|---|
| rot_direction | str | ccw | ccw/cw | direction of how you want to rotate the input images |

The `dyda_config` of the `data_rotater` contains only one parameter, `rot_direction`. This parameter determines the rotation angle of the input images.

By default, `rot_direction` is set to as "ccw", means counterclockwise. You can try to set it as "cw" so that the input will be flipped horizontally. 

### tflite_detector component

|  dyda config | type | default value | range | description |
|---|---|---|---|---|
|model_file| str| /usr/share/dlmodels/mobilenet-ssd-coco-tflite-2.0.0/model.tflite | file path | Path to tflite model file |
|label_map | str | /usr/share/dlmodels/mobilenet-ssd-coco-tflite-2.0.0/labels.txt | file path | Path to label file called by TensorFlow |
|num_threads| int | 4 | 1 - number of system cores | How many threads you want to use |

`model_file` is the path to the tflite model used by AIKEA, if you have your own tflite model, you can change the path to your own one; same for `label_map` file.

`num_threads` determines how many threads you want to use to run tflite object detection. If you wish to release some resources from AIKEA engine, you may set a lower number for it. However, less computing resources also means lower precision of object detection results. 

### conf_determinator_0 component

|  dyda config | type | default value | range | description |
|---|---|---|---|---|
|threshold|float|0.4|0-1|Threshold to filter deep learning results|

`threshold` can be used to filter deep learning results. For example, if `threshold` is set to 0.4, any result with a lower confidence score will not be passed to the next component. Lower the `threshold` values, more sensitive AIKEA is.

### label_determinator component

|  dyda config | type | default value | range | description |
|---|---|---|---|---|
|target|list of strings|["person"]|see below for labels supported by AIKEA|Determine the target objects|

`target` determine what to display on final output image. As for what can be displayed, you can refer to `label_map`

### roi_determinator component

|  dyda config | type | default value | range | description |
|---|---|---|---|---|
|use_external_meta|bool|true|true/false|Whether or not you want to read global parameters for the pipeline|

If you want to determine global parameters for the pipeline, such as determine the region of interests, you may input a metadata to it and enable `use_external_meta`. This is the advanced feature of dyda, please read the main tutorial of it to know more details.

### accumulator component

|  dyda config | type | default value | range | description |
|---|---|---|---|---|
|comp_rule| str | mean | mean/sum|rule used by accumulator|
|agg_key| str|confidence|keys of dyda results|key-value used by accumulator|
|agg_num| int | 5 | >0 | how many frames you want to aggregate the results together|
|toal_ids| int | 1000 | >0 | how many track IDs are used in the system|

### conf_determinator component

|  dyda config | type | default value | range | description |
|---|---|---|---|---|
|threshold| float | 0.5 | 0-1 |  Threshold applied to the final confidence score|

While the prior `conf_determinator_0` sets the confidence threshold to the *raw results*, this component, `conf_determinator` sets the confidence threshold to the *calculated results* after all the components we talked about earlier. Lower the value is, more sensitive it is.

### result_filter component

|  dyda config | type | default value | range | description |
|---|---|---|---|---|
|interval| int | 10 | > 0 | Report frequency|

`interval` is the report frequency of AIKEA. Since the result is calculated for every frame, it will be very annoying if all results are sent to Telegram as notifications to users. Considering the FPS of AIKEA is about 1, setting `interval` to 10 means that the notification will only be sent every 10 seconds. If you want AIKEA to report less results, set it to a higher value.

### final_img_output component

This component determines the style of the output image without text and bounding boxes.

|  dyda config | type | default value | range | description |
|---|---|---|---|---|
|patch_color| [int, int, int] | [0-255, 0-255, 0-255] |  Color of bounding box|
|patch_line_width| int | 6| >0 | The width of the bounding box|
|text_space| int | 30 | >0 | Space between bounding box and "key_to_patch" text|
|key_to_patch| list of strings|  ["label"] | Refer to Dyda results format | The key-value pairs to be displayed next to the bounding box|
|customized_color| list of defined colors in [B, G, R] | See AIKEA pipeline | See AIKEA pipeline | Custom colors for labels|

`patch_color` defines the default color of bounding box in the form of [Blue, Green, Red].
`text_space` defines the space between bounding box and `key_to_patch` text. Count from top-left of the bounding box.
`customized_color` allows you to setup different colors for different labels. Take the following for example

```
"customized_color": {"person": [0, 0, 255], "car":[0, 255, 0]}, ...}
```

it means, if the label matches "person", the color of the bounding box will be [0, 0, 255], and the color of bouding box for *car* label will be [0, 255, 0]


## Parameters you might be interested

1. "threshold" in `conf_determinator_0`, set it to a larger number if you think the AIKEA is too sensitive, and vice versa. It should between 0 and 1.

2. "target" in `label_determinator`, if you want to detect elephant in the room, you can change it to ["elephant"]. Or you want to detect cat, dog, horse, sheep, you can change it to ["cat", "dog", "horse", "sheep"]

3. "threshold" in `conf_determinator`, same as "threshold" in `conf_determinator_0`, set it to a larger number if you think the AIKEA is too sensitive, and vice versa. It should between 0 and 1. 

    Note: it should larger than "threshold" in `conf_determinator_0`, or it will be meaningless. `conf_determinator_0` and `conf_determinator` are like two filters, "threshold" gets larger, it is more difficult to go through the filter.

4. "interval" in `result_filter`, if you feel AIKEA send message too frequently, set it larger. It should be a positive integer.

5. "customized_color" in `final_img_ouput`, you can change the bounding box's color of  every label. You can refer to https://www.w3schools.com/colors/colors_picker.asp to know the color's rgb. 

    Note: the website show you rgb, you should change it to bgr. For example, the website show you `rgb(102, 255, 204)`, and you want to use this color to bound you cat. You should set it {"cat": [204, 255, 102]}

    Others parameters we do not recommend you to change, unless you well know what the parameter is doing.

## objects AIKEA can detect

person, bicycle, car, motorcycle, airplane, bus, train, truck, boat, traffic light, fire hydrant, 

stop sign, 
parking meter,
bench,
bird,
cat,
dog,
horse,
sheep, 
cow, 
elephant, 
bear, 
zebra, 
giraffe, 

backpack, 
umbrella, 
handbag, 
tie, 
suitcase, 
frisbee, 
skis, 
snowboard, 
sports ball, 
kite, 
baseball bat, 
baseball glove, 
skateboard, 
surfboard, 
tennis racket, 
bottle, 
wine glass,
cup, 
fork, 
knife, 
spoon, 
bowl, 

banana, 
apple, 
sandwich, 
orange, 
broccoli, 
carrot, 
hot dog, 
pizza, 
donut, 
cake, 
chair, 
couch, 
potted plant, 
bed, 
dining table, 
toilet, 

tv, 
laptop, 
mouse, 
remote, 
keyboard, 
cell phone, 
microwave, 
oven, 
toaster, 
sink, 
refrigerator, 
book, 
clock, 
vase, 
scissors, 
teddy bear, 
hair drier, 
toothbrush