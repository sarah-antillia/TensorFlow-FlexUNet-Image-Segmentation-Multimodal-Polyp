<h2>TensorFlow-FlexUNet-Image-Segmentation-Multimodal-Polyp (2026/07/03)</h2>
Sarah T. Arai<br>
Software Laboratory antillia.com<br><br>
This is the first experiment of Image Segmentation for <b>Multimodal-Polyp</b> based on our <a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
TensorFlowFlexUNet Image Segmentaton Model</a> 
(TensorFlow Flexible UNet Image Segmentation Model for Multiclass), 
and a 512x* pixels PNG
<a href="https://drive.google.com/file/d/1-KkZ2YfzSHaxd0t_nbaibfQm-WSSMtsK/view?usp=sharing">
<b>Multimodal-Polyp-ImageMask-Dataset.zip</b></a>, which was derived by us from <br><br>
<b>PolypDB_modality_wise</b> subset of 
<a href="https://www.kaggle.com/datasets/debeshjha1/polypdb/data">
<b>PolypDB
</b></a> by Debesh Jha.<br><br>
<b>Actual Image Segmentation for Multimodal-Polyp Images of 512x* pixels </b><br>
As shown below, the inferred masks predicted by our segmentation model trained by the dataset appear similar to the ground truth masks.
<br><br>
<table >
<tr>
<th width="320" height="20">Input: image</th>
<th width="320" height="20">Mask (ground_truth)</th>
<th width="320" height="20">Prediction:inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test/images/0d455547-93ec-4503-94a9-7290a34ae665.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test/masks/0d455547-93ec-4503-94a9-7290a34ae665.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test_output/0d455547-93ec-4503-94a9-7290a34ae665.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test/images/78dcec71-bb93-4c22-ab80-ad8e49062b47.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test/masks/78dcec71-bb93-4c22-ab80-ad8e49062b47.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test_output/78dcec71-bb93-4c22-ab80-ad8e49062b47.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test/images/HMUH_08 200822_200818_BN056_004.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test/masks/HMUH_08 200822_200818_BN056_004.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test_output/HMUH_08 200822_200818_BN056_004.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>1  Dataset Citation</h3>
The dataset used here was derived from <br><br>
<b>PolypDB_modality_wise</b> subset of 
<a href="https://www.kaggle.com/datasets/debeshjha1/polypdb/data">
<b>PolypDB
</b></a> by Debesh Jha.
<br>
<br>
The following explanation was taken from the above web site.<br><br>
<b>About Dataset</b><br>
Colonoscopy is the primary method for examination, detection, and removal of polyps. 
Regular screening helps detect and prevent colorectal cancer at an early curable stage. 
However, challenges such as variation among the endoscopists' skills, bowel quality preparation, 
and complex nature of the large intestine which cause large number of polyp miss-rate. 
These missed polyps can develop into cancer later on, which underscores the importance of improving 
the detection methods. A computer-aided diagnosis system can support physicians by assisting in detecting overlooked polyps. <br>
However, one of the important challenges for developing novel deep learning models for automatic polyp detection and 
segmentation is the lack of publicly available, multi-center large and diverse datasets.<br>
 To address this gap, we introduce PolypDB, a large scale publicly available dataset that contains 3934 still polyp images a
 nd their corresponding ground truth from real colonoscopy videos to design efficient polyp detection and 
 segmentation architectures. The dataset has been developed and verified by a team of 10 gastroenterologists. <br><br>
 PolypDB comprises of images from five modalities: <br>
 <b>Blue Light Imaging (BLI)</b>, <br>
 <b>Flexible Imaging Color Enhancement (FICE)</b>, <br>
 <b>Linked Color Imaging (LCI)</b>,<br>
 <b>Narrow Band Imaging (NBI)</b>, and <br>
 <b>White Light Imaging (WLI)</b><br>
   and three medical centers from Norway, Sweden and Vietnam. <br><br>
Thus, we split the dataset based on modality and medical center for modality-wise and center-wise analysis.<br>
 We provide a benchmark on each modality using eight popular segmentation methods and six standard 
 benchmark polyp detection methods. Furthermore, we also provide benchmark on center-wise under 
 federated learning settings. <br>
 Our dataset is public and can be downloaded at url <a href="https://osf.io/pr7ms/">https://osf.io/pr7ms/</a>. <br>
 More information about the dataset, segmentation, detection, federated learning benchmark and train-test split can be
  found in url <a href="https://github.com/DebeshJha/PolypDB">https://github.com/DebeshJha/PolypDB</a>.
<br><br>
<b>License</b><br>
Unknown<br>
<br>
<h3>
2 Multimodal-Polyp ImageMask Dataset
</h3>
<h3>
2.1 Download ImageMask Dataset
</h3>
 If you would like to train this Multimodal-Polyp Segmentation model by yourself,
please download our dataset <a href="https://drive.google.com/file/d/1-KkZ2YfzSHaxd0t_nbaibfQm-WSSMtsK/view?usp=sharing">
<b>Multimodal-Polyp-ImageMask-Dataset.zip</b> 
</a>
 on the google drive,
expand the downloaded, and put it under <b>./dataset/</b> to be:
<pre>
./dataset
└─Multimodal-Polyp
    ├─test
    │   ├─images
    │   └─masks
    ├─train
    │   ├─images
    │   └─masks
    └─valid
        ├─images
        └─masks
</pre>
<br>
<b>Multimodal-Polyp Statistics</b><br>
<img src ="./projects/TensorFlowFlexUNet/Multimodal-Polyp/Multimodal-Polyp_Statistics.png" width="512" height="auto"><br>
<br>
As shown above, the number of images of train and valid datasets is large enough to use for a training set of our segmentation model.
<br><br>
<h3>
2.2 Derivation of Multimodal-Polyp ImageMask Dataset
</h3>
The folder structure of the original <b>PolypDB</b> dataset is the following.<br>
<pre>
./PolypDB
├─PolypDB_center_wise
│  ├─BKAI
│  │  ├─BLI
│  │  │  ├─images
│  │  │  └─masks
│  │  ├─FICE
│  │  │  ├─images
│  │  │  └─masks
│  │  ├─LCI
│  │  │  ├─images
│  │  │  └─masks
│  │  └─WLI
│  │      ├─images
│  │      └─masks
│  ├─Karolinska
│  │  └─WLI
│  │      ├─images
│  │      └─masks
│  └─Simula
│      ├─NBI
│      │  ├─images
│      │  └─masks
│      └─WLI
│          ├─images
│          └─masks
└─PolypDB_modality_wise
    ├─BLI
    │  ├─images
    │  └─masks
    ├─FICE
    │  ├─images
    │  └─masks
    ├─LCI
    │  ├─images
    │  └─masks
    ├─NBI
    │  ├─images
    │  └─masks
    └─WLI
        ├─images
        └─masks
</pre>
We generated a 512x* pixels PNG images and masks dataset from the JPG and PNG files in all modality_wise folders under <b>PolypDB_modality_wise</b> folder. 
<br>
<br>
<h3>
2.3 Train Sample Images and Masks
</h3>
<b>Train sample images</b><br>
<img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/asset/train_images_sample.png" width="1024" height="auto">
<br>
<b>Train sample masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/asset/train_masks_sample.png" width="1024" height="auto">
<br>
<h3>
3 Train TensorflowFlexUNet Model
</h3>
 We trained Multimodal-Polyp TensorFlowFlexUNet Model by using the 
<a href="./projects/TensorFlowFlexUNet/Multimodal-Polyp/train_eval_infer.config"> <b>train_eval_infer.config</b></a> file. <br>
Please move to ./projects/TensorFlowFlexUNet/Multimodal-Polyp and run the following bat file.<br>
<pre>
>1.train.bat
</pre>
, which simply runs the following command.<br>
<pre>
>python ../../../src/TensorFlowFlexUNetTrainer.py ./train_eval_infer.config
</pre>
<hr>

<b>Model parameters</b><br>
Defined a small <b>base_filters=16</b> and a large <b>base_kernels=(11,11)</b> for the first Conv Layer of Encoder Block of 
<a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet.py</a> 
and a large <b>num_layers=8</b> (including a bridge between Encoder and Decoder Blocks).
<pre>
[model]
image_width    = 512
image_height   = 512
image_channels = 3
input_normalize = True
normalization  = False
num_classes    = 2
base_filters   = 16
base_kernels  = (11,11)
num_layers    = 8
dropout_rate   = 0.05
dilation       = (1,1)
</pre>
<b>Learning rate</b><br>
Defined a small learning rate.  
<pre>
[model]
learning_rate  = 0.0001
</pre>
<b>Loss and metrics functions</b><br>
Specified "categorical_crossentropy" and "dice_coef_multiclass".<br>
<pre>
[model]
loss           = "categorical_crossentropy"
metrics        = ["dice_coef_multiclass"]
</pre>
<b >Learning rate reducer callback</b><br>
Enabled learing_rate_reducer callback, and a small reducer_patience.
<pre> 
[train]
learning_rate_reducer = True
reducer_factor     = 0.4
reducer_patience   = 4
</pre>
<b>Early stopping callback</b><br>
Enabled early stopping callback with patience=10 parameter.
<pre>
[train]
patience      = 10
</pre>
<b>Infer section</b><br>
<pre>
[infer] 
images_dir    = "./mini_test/images/"
output_dir    = "./mini_test_output/"
</pre>
<b>RGB color map</b><br>
rgb color map dict for Multimodal-Polyp 1+1 classes.<br>
<pre>
[mask]
mask_file_format = ".png"
;Multimodal-Polyp 1+1
rgb_map {(0, 0, 0): 0, (255, 255, 255):1}
</pre>
<b>Epoch change inference callbacks</b><br>
Enabled epoch_change_infer callback.<br>
<pre>
[train]
epoch_change_infer     = True
epoch_change_infer_dir =  "./epoch_change_infer"
epoch_change_infer     = False
epoch_change_infer_dir =  "./epoch_change_infer"
num_infer_images =  6
</pre>
By using this <b>epoch_change_infer</b> callback, on every epoch_change, the <b>infer</b> method of the 
<a href="./src/TensorFlowFlexModel.py">TensorFlowFlexModel</a> class 
can be called
 for 6 images in <b>mini_test</b> folder specified in <b>tiledinfer</b> section. This will help you confirm how the predicted mask changes 
 at each epoch during your training process.<br> <br> 
<b>Epoch_change_inference output at starting (1,2,3)</b><br>
<img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/asset/epoch_change_infer_at_start.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at ending (12,13,14)</b><br>
<img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/asset/epoch_change_infer_at_middlepoint.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at ending (26,27,28)</b><br>
<img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/asset/epoch_change_infer_at_end.png" width="1024" height="auto"><br>

<br>
In this experiment, the training process was stopped at epoch 28 by EarlyStoppingCallback.<br><br>
<img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/asset/train_console_output_at_epoch28.png" width="1024" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/Multimodal-Polyp/eval/train_metrics.csv">train_metrics.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/eval/train_metrics.png" width="520" height="auto"><br>

<br>
<a href="./projects/TensorFlowFlexUNet/Multimodal-Polyp/eval/train_losses.csv">train_losses.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/eval/train_losses.png" width="520" height="auto"><br>
<br>
<h3>
4 Evaluation
</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/Multimodal-Polyp</b> folder, 
and run the following bat file to evaluate TensorflowFlexUNet model for Multimodal-Polyp.<br>
<pre>
>./2.evaluate.bat
</pre>
This bat file simply runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetEvaluator.py  ./train_eval_infer.config
</pre>
Evaluation console output:<br>
<img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/asset/evaluate_console_output_at_epoch28.png" width="1024" height="auto">
<br><br>Image-Segmentation-Multimodal-Polyp

<a href="./projects/TensorFlowFlexUNet/Multimodal-Polyp/evaluation.csv">evaluation.csv</a><br>
The loss (categorical_crossentropy) to the tiledly split <b>Multimodal-Polyp/test</b> was not low, and dice_coef_multiclass 
very not high as shown below.
<br>
<pre>
categorical_crossentropy,0.0911
dice_coef_multiclass,0.9576
</pre>
<br>
<h3>5 Inference</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/Multimodal-Polyp</b> folder, and run the following bat file to infer segmentation regions for images by the Trained-TensorflowFlexUNet model for Multimodal-Polyp.<br>
<pre>
>./3.infer.bat
</pre>
This simply runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetInferencer.py ./train_eval_infer.config
</pre>
<hr>
<b>mini_test_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/asset/mini_test_images.png" width="1024" height="auto"><br>
<b>mini_test_mask(ground_truth)</b><br>
<img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/asset/mini_test_masks.png" width="1024" height="auto"><br>
<hr>
<b>Inferred test masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/asset/mini_test_output.png" width="1024" height="auto"><br>
<br>
<hr>
<b>Enlarged images and masks for Multimodal-Polyp of 512x* pixels</b><br>
As shown below, the inferred masks predicted by our segmentation model trained by the dataset appear similar to the ground truth masks,
except the first and second cases.
<br>
<br>
<table>
<tr>
<th>Input: image</th>
<th>Mask (ground_truth)</th>
<th>Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test/images/0ac12a79-411c-4c97-96bc-7ef235d30197.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test/masks/0ac12a79-411c-4c97-96bc-7ef235d30197.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test_output/0ac12a79-411c-4c97-96bc-7ef235d30197.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test/images/1e3d18ed-9f65-4abe-911c-0d0e35ffee30.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test/masks/1e3d18ed-9f65-4abe-911c-0d0e35ffee30.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test_output/1e3d18ed-9f65-4abe-911c-0d0e35ffee30.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test/images/bc96fe0f-9c74-43b2-bedb-de129365ea5a.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test/masks/bc96fe0f-9c74-43b2-bedb-de129365ea5a.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test_output/bc96fe0f-9c74-43b2-bedb-de129365ea5a.png" width="320" height="auto"></td>
</tr>


<tr>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test/images/9c172dff-039c-4bff-a50e-c54786eeb47b.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test/masks/9c172dff-039c-4bff-a50e-c54786eeb47b.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test_output/9c172dff-039c-4bff-a50e-c54786eeb47b.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test/images/ca31cf83-dc84-4623-b126-c3d83570f2cd.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test/masks/ca31cf83-dc84-4623-b126-c3d83570f2cd.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test_output/ca31cf83-dc84-4623-b126-c3d83570f2cd.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test/images/HMUH_06 200731_200720_BN024_012.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test/masks/HMUH_06 200731_200720_BN024_012.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Multimodal-Polyp/mini_test_output/HMUH_06 200731_200720_BN024_012.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>
References
</h3>
<b>1. PolypDB: A Curated Multi-Center Dataset for Development of AI Algorithms in Colonoscopy
</b><br>
Debesh Jha et al.<br>
<a href="https://arxiv.org/pdf/2409.00045">
https://arxiv.org/pdf/2409.00045
</a>
<br>
<br>
<b>2. PolypDB</b><br>
Debesh Jha<br>
<a href="https://github.com/DebeshJha/PolypDB">
https://github.com/DebeshJha/PolypDB
</a>
<br>
<br>
<b>3. TensorFlow-FlexUNet-Image-Segmentation-Merged-Polyp</b><br>
Toshiyuki Arai <br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Merged-Polyp">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Merged-Polyp
</a>
<br>
<br>
<b>4. TensorFlow-FlexUNet-Image-Segmentation-Gastrointestinal-Polyp</b><br>
Toshiyuki Arai <br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Gastrointestinal-Polyp">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Gastrointestinal-Polyp
</a>
<br>
<br>
<b>5. TensorFlow-FlexUNet-Image-Segmentation-Sessile-Polyp</b><br>
Toshiyuki Arai <br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Sessile-Polyp">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Sessile-Polyp
</a>
<br>
<br>
<b>6. TensorFlow-FlexUNet-Image-Segmentation-Model</b><br>
Toshiyuki Arai <br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model
</a>
<br>
<br>
