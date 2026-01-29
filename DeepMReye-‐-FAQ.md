# Frequently Asked Questions (FAQ) about DeepMReye

### What is DeepMReye and what does it do? 
* DeepMReye is a deep learning framework for camera-less eye tracking in functional magnetic resonance imaging (fMRI). Rather than using an MR-compatible camera, DeepMReye reconstructs viewing behavior directly from the MR-signal of the eyeballs. It works even in existing data and when the eyes are closed, enabling even the smallest MRI facilities and hospitals to use eye tracking for a wide range of research and clinical applications.

### Does DeepMReye need to be trained?
* The short answer is yes. If you want highest accuracy, you will need to train DeepMReye on data acquired using your fMRI scan sequence. That said, we provide a range of [pre-trained models](https://osf.io/mrhk9/) that can easily be fine-tuned on your data. Also see next question. 

### Can I use the pretrained model out of the box?
* The pretrained models provide a strong starting point for fine-tuning DeepMReye on new datasets. However, we do not recommend using them out of the box without validation. 
* If you choose to use a pretrained model directly, please validate its output in your own data—for example by comparing predictions against camera-based eye tracking (in a subset of participants), known stimulus coordinates, or another appropriate ground truth. The optimal validation strategy depends on your experimental design and data quality. 
* Without fine tuning, the accuracy of the pretrained models will largely depend on the similarity between your fMRI scan sequence and the ones used for model training, as well as on the viewing behavior you test.

### Do I need training data for every participant? 
* No. DeepMReye generalizes across participants. You can train it on some, and decode from others, including existing datasets.

### Do I need any camera-based eye tracking data?
* No. You could scan an eye-tracking calibration script and train the model on the stimulus coordinates. If you do, make sure you sample a wide range of coordinates, covering a larger area than your stimulus.

### How much data is required for model training?
* The more data the better. However, we found that 8-10 participants with around 10 minutes worth of training data each can be enough for decoding free viewing with high accuracy with a model trained from scratch. Importantly, when training the model, you will learn how well it performs in your data (e.g., based on its training performance scores), meaning that you can still add more data to the model training if a higher accuracy is required.

### Should I train from scratch or fine-tune a pretrained model? 
* If you have enough training data (see previous question), training from scratch is definitely possible. However, fine-tuning a pretrained model (e.g., using [these weights](https://osf.io/23t5v)) can reduce the amount of training data required significantly and therefore outperforms training from scratch in many cases. Ultimately, which option is right for you is an empirical question-you could simply try both (starting with fine tuning).
* When fine tuning your model, make sure to try out a range of settings (e.g., vary the number of epochs and steps-per-epoch). The optimal fine tuning strategy depends on your data and the type of viewing behavior it involves.

### When acquiring training data, should I prioritize the number or participants or the amount of data per participant? 
* Increasing the number of participants has a larger effect on model performance than increasing the amount of data per participant, so prioritize the former.

### How do I train or fine-tune the model? 
* This [Jupyter notebook](https://github.com/DeepMReye/DeepMReye/blob/main/notebooks/deepmreye_example_usage.ipynb) explains how to train the model from scratch.
* This [Jupyter notebook](https://github.com/DeepMReye/DeepMReye/blob/main/notebooks/deepmreye_example_usage_pretrained_weights.ipynb) explains how to use the pretrained model on existing data.

### What are the minimal fMRI preprocessing steps?
* The minimal MRI preprocessing step is realignment (or motion correction). All other steps are optional.

### Do I need to delineate the eyes in my data when using DeepMReye? 
* No. DeepMReye detects the eyes automatically using a 3-step eyeball coregistration procedure described in detail in the [paper](https://www.nature.com/articles/s41593-021-00947-w). However, the pipeline produces quality control figures for each data file you supply. Make sure you check those files carefully to ensure the coregistration worked. 

### Does DeepMReye require a specific fMRI sequence? 
* No. In the paper, we tested 15 different scan protocols with variable voxel size, repetition time etc. It worked in all cases as long as the training and testing data were acquired with the same sequence. However, the phase encoding direction can have a large effect (see next question).

### Does the phase-encoding direction matter for DeepMReye? 
* Yes, the phase-encoding direction can have an influence, since the eyes are either stretched out (P>>A) or squished together (A>>P), the latter of which can be a problem. It is good if the eyes are warped outwards, check your images!

### How does the eye-tracking data need to be preprocessed?
* Thoroughly clean the eye-tracking data to remove tracking artefacts and noise. You want to train the model on the cleanest data possible. When in doubt, rather exclude a datapoint than keeping it in for model training or fine-tuning. Typically, we removed blinks and tracking artefacts, and then smoothed the data with a 100ms kernel, but ultimately it is your decision what you consider "clean enough" data for your analysis. 
* After cleaning your eye tracking data, you then downsample it such that you obtain 10 gaze coordinates per functional volume. For a TR of 1 s, this corresponds to 10 Hz.

### The temporal resolution of DeepMReye is lower than the one of a camera. Isn't that a problem? 
* Not necessarily, and it completely depends on your question. By default, DeepMReye decodes 10 gaze coordinates per functional volume. For a repetition time of 1 s, this corresponds to 10 Hz eye tracking. While this may sound low compared to cameras, remember that humans perform around 5 fixations per second during free viewing, meaning that most of the variance in your gaze data will be explainable with a 5 Hz eye tracker. For many questions, especially those seeking to relate the decoded gaze data to brain activity measured with fMRI, lower resolution eye tracking is more than enough. 
* If you are pursuing question that require higher resolution eye tracking (e.g., studying saccade curvature), we recommend using a camera eye tracker. Please read the response to the next question as well. 

### Should I use the 10 decoded gaze coordinates or average them to obtain 1 gaze coordinate per functional volume? 
* It depends on your research question, but know that the order of the 10 decoded "sub-TR" gaze coordinates can be off. This makes sense considering that the model decodes 10 gaze positions from a single image, and that on this image, left-to-right eye movements may look similar as right-to-left eye movements etc. Therefore, if you are using the sub-TR gaze positions, please validate its performance well in your training data, and think carefully about how you could address your question despite this limitation.
* Having said the above, even a single gaze position per functional volume (e.g., the median of the 10 decoded coordinates) explains a surprising amount of variance in camera eye tracking data, typically 80-90% during free viewing of images and movies, which may be enough for many gaze-informed analyses of hemodynamic signals in the brain.

### Does the sub-TR model use temporal interpolation or reslicing?
* No, DeepMReye decodes 10 gaze coordinates per functional volume by default. The only difference between the default model and the sub-TR model is that, in the former case, the median across the 10 coordinates is computed.

### Does DeepMReye work for 7T and 3T fMRI? 
* Yes, DeepMReye works well both on 3T and 7T. Please let us know if you used it successfully on any other field strength.

### What if the eyeballs are cut off on my fMRI images? 
* The eyes need to be on the fMRI images. If they are missing, DeepMReye will not work. While partial cut-off can be ok, make sure the eyeball coregistration worked (e.g., by inspecting the produced quality control figures) and that the model performance meets your expectations during model training or fine-tuning. 

### Do I need to account for a dynamic lag? 
* No. DeepMReye reconstructs gaze behavior directly from instantaneous structural changes of the eyes and optic nerves. You do not need to account for any hemodynamic lag. However, if you want to link the decoded gaze measures to brain activity, you will need to account for it somehow after the decoding (e.g., through HRF-convolution of your gaze regressors).

### Can DeepMReye be used to decode from brain voxels instead of eye voxels? 
* Absolutely. In the [paper](https://www.nature.com/articles/s41593-021-00947-w), we used the same pipeline to decode gaze position from V1 (Paper Figure 2E). However, when decoding from brain voxels, you will need to shift the eye-tracking data relative to the fMRI data to accommodate for the hemodynamic lag.

### Is the decoding output in degrees visual angle?
* When you train a model from scratch, you can train it on whatever coordinate system you like. When using one of our pretrained models, including fine-tuning, visual degrees are assumed.

### Does DeepMReye work for other species like non-human data (e.g., other primates, dogs)? 
* We have not tested this but in principle it should definitely work. The one thing you would need to update is the eyeball coregistration step, specifically by replacing the human eyeball template with your own non-human eyeball template. This template can be easily created by manually delineating the eyeballs and optic nerves in your data (e.g., using [ITK-SNAP](http://www.itksnap.org)).