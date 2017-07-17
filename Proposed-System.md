![alt text](https://drive.google.com/uc?id=0B3ydbkt5jAUyLUUtc2hUWm5GdzQ "Schematic diagram of the proposed system")
##### *Schematic diagram of the proposed system for discovery of characters in animation movies*  
***

**Our proposed system for animation movie character dictionaries**  
We propose an unsupervised approach which requires no prior information about the characters in a movie. 
We first use a deep neural network based object detector that is trained on natural photographs to identify a set of initial character candidates.
These candidates are further pruned using saliency constraints and object tracking.
A character dictionary per movie is then generated from exemplars obtained by clustering these candidates.
we were able to identify both anthropomorphic and non-anthropomorphic characters in a dataset of forty-six animation movies with varying composition and character design.
***

**Some example outputs of animation movie character dictionaries**  
> (Click on the images to enlarge them)  
[![alt text](https://drive.google.com/uc?id=0B3ydbkt5jAUycVZTc3FMbzg2RFU "Cars 2 (2011)")](https://drive.google.com/uc?id=0B3ydbkt5jAUyaklpLTRFYmh4M0U)
[![alt text](https://drive.google.com/uc?id=0B3ydbkt5jAUyNWNMNXJ3WjFGeVk "Free Birds (2014)")](https://drive.google.com/uc?id=0B3ydbkt5jAUyNHBMc2tHV2RsOVk)
[![alt text](https://drive.google.com/uc?id=0B3ydbkt5jAUydEo0Vzk3MVUwZjg "Frozen (2013)")](https://drive.google.com/uc?id=0B3ydbkt5jAUyWU5wSXFYTjB4Z1k)
***

**Evaluation of the proposed system on forty-six movies**  
![alt text](https://drive.google.com/uc?id=0B3ydbkt5jAUyQ1pJYjFseEhrT0k "Performance Evaluation")