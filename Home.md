# Welcome to the AniRef-yolov8 wiki!
This page goes through the detailed usage of each feature of this project. If you have any question, please submit it as an issue. 
### Installation Tips
Pip will default to install the CPU version of PyTorch and torchvision for you, and if you have a powerful GPU, you should install the CUDA(GPU) version of PyTorch to get faster inference. You can find the wheels on [this site](https://download.pytorch.org/whl/torch_stable.html).
### Launching 
![image](https://user-images.githubusercontent.com/107384280/226222045-0f633440-5b69-4a7a-b9d2-6d47279c81b1.png)
You will see two URLs being generated for the app. You can use the local URL if you only want to use the app on your own machine, and you can use the public URL to let people access the app from the internet. 

### Usage
#### Command line arguments
* ```-h``` or ```--help```:show all command line options
* ```--share```:expose the web app to public
* ```--inbrowser```:open the web app in browser
* ```--port [PORT]```:specify the server port, random if not specified
* ```--model_dir [PATH]```:specify the models folder containing yolov8 and line art models 


#### Character Detection
The Inference tab is for character detection based on YOLOv8. This either extracts frames that contain anime characters from a video or show detection result on a video. <br><br>

##### Basic Usage
![image](https://user-images.githubusercontent.com/107384280/226223224-76902ea0-11f9-488f-b4cd-5fc7b1a31e7d.png)<br>

**Output format** specifies whether the output will be a series of images from the video containing the characters or a video with bounding boxes and confidence scores for the detection result of the video. <br><br>

**Output annotation mode** specifies the annotation format of the detection results and only applies when "imgs" is chosen for **Output format**.<br><br>


**Model** specifies which YOLOv8 model to use for character detection. The sizes of the models increase as n<s<m<l. Larger models can perform better on more complicated tasks, while smaller models have faster inference speeds.<br><br>

Results will be shown under the submit button once the inference is completed. If "imgs" is chosen for **Output format**, the results will be shown in a gallery, and if "video" is chosen for **Output format**, the result will be shown as a video. You can find the result in either the **video_to_imgs** folder or **video_to_video** folder in the **output** folder. <br><br>

**View it in your folder** button will open the file explorer of the folder the result is saved to. Notice that this doesn't work while using the public URL. 

**Send to mark character** will send the results from video to imgs to the **Mark Characters** tab. This only works when the results gallery is showing results from video to imgs. 
##### Advanced Usage
![image](https://user-images.githubusercontent.com/107384280/226224410-d491f157-05b8-4ae5-8ea7-1046f970745e.png)<br><br>
The **Advanced** accordion provides more advanced settings for Character detection. <br><br>

**Detection confidence threshold** specifies the lower bound of confidence that will be considered in the result. Any bounding box with a confidence score lower than this value will be dropped. We suggest using 0.1-0.2 for this setting.<br><br>

**Box Merging Threshold** specifies the upper bound of IOU score used for the NMS process in object detection. In other words, the larger this value is, the more two bounding boxes overlap. The higher this threshold is, the more overlapping bounding boxes will be produced. <br><br>

**Keyframe Threshold** specifies the lower bound of difference between two frames to be considered different for video to imgs. The lower this value is, the more keyframes will be produced. 

**Detection Padding** specifies the padding of each bounding box. <br><br>

#### Character Identification
![image](https://user-images.githubusercontent.com/107384280/226226404-fe2b31d4-8e6d-47ef-820b-668c00ba12f2.png)<br>
The Mark Characters tab is used to identify characters given a few reference images. 
1. First, drag and drop some reference images of the character you want to identify to **Character Reference Image** box on the sidebar, and the program will generate related tags for the character based on the image. Uncheck any undesired or confounding tags, and add more tags by dragging in more images. <br><br> Tips: You can change the **Tagging threshold** to control how many tags are generated from one image. Lower value will generate more tags. 

2. Next, after you are done adding the tags, type in the name of the character in the **Character Name** textbox, and press the **Save Character** button. This will save the checked tags for this character and add the character to the identification target options. <br><br> Tips: If you have multiple characters, keep the tags that distinguishes each characters from other characters. Some examples are: pink_hair, brown_eyes, short_hair. 

3. After you finish adding characters, upload the image files in the **Upload dataset** box for identifying characters in these images. Check the characters you want to identify in the **Target Chracters** checkbox group. <br><br> Tips: Similarity threshold sets the lower bound of calculated similarity for an image for be considered as similar to a character. A higher value will usually result in more accurate classification results, while filtering out more possible correct results. We suggest using 0.4-0.6 for this setting. 

4. Press **Start marking!** button and the program will start marking the characters. Results will be displayed under the button after the process is done, and all the images will be saved to the mark_character folder under output folder.<br><br>

#### Postprocessing
This tab currently supports 3 features: Make grids, Extract line art, Upscaling. 
##### Make grids
![image](https://user-images.githubusercontent.com/107384280/226229008-ef077e21-7d84-4d86-bf4d-83b61b78fccc.png)
<br>
This function allows you to upload image files in the **Upload dataset** box and make them into grids. <br><br>

**Grid Rows** and **Grid Columns** allow you to change how many rows and columns are there in a grid. **Grid size** allows you to change the size of each block in a grid. Notice that a too larger grid size can make your browser slow. <br><br> 

The results of making grids are saved in the postprocess/grids folder under the output folder. <br><br>

##### Extract line art
![image](https://user-images.githubusercontent.com/107384280/226229671-7d717d4f-174b-4ff4-9512-9225983b67d0.png)
<br>
This function allows you to upload image files in the **Upload dataset** box and extract the line art. <br><br>

**Iteration** and **Dilation kernel size** allow you to change the iterations of dilation through the process. The larger this value is, the thicker the line will be. **Gaussian blur kernel size** allows you to change the kernel size of the Gaussian blur used in the process. A larger value will usually result in smoother lines. Notice that this does not perform well on very blurry or low-quality images. <br><br> 

The results of making grids are saved in the postprocess/lineart folder under the output folder. <br><br>

##### Upscaling
![image](https://user-images.githubusercontent.com/107384280/226230518-7df1778b-84eb-4b05-97ee-0c03b6502ca2.png)
<br>
This function allows you to upload image files in the **Upload dataset** box and upscale the images. <br><br>

**Scale to** allows you to choose how much larger the original size will be scaled to. We suggest using 2 or 4 for this value. <br><br>

**Model** allows you to choose which model to use for upscaling. <br><br>

**Sharpen** allows you to sharpen the images after upscaling when the **Sharpen** checkbox is checked.<br><br> 

The results of making grids are saved in the postprocess/upscale folder under the output folder. <br><br>




