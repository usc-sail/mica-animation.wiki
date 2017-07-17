# Unsupervised Discovery of Character Dictionaries in Animation Movies

Multimedia analyses of movie content have predominantly focused on live-action TV. Although, there has been a steady rise in the production of animation movies, limited research has been conducted to understand this movie genre. 
% The target audience of animation movies are mostly children, and they often have a global reach and appeal.
Automatic content analyses of animation movies can enable an objective understanding of character (actor) representations and portrayals in a movie. They can also help illuminate potential markers of unconscious biases and their impact.
A dearth of multimedia research in this field may be due to the complexity and heterogeneity in the design of animated characters -- an extremely challenging problem to be generalized by a single method or model.
In this paper, we address the problem of automatically discovering characters in animation movies as a first step towards automatic character labeling in these media.
% Movie-specific character dictionaries can serve as a powerful first step for scalable automatic content analysis.
Movie-specific character dictionaries can act as a powerful key for subsequent content analysis at scale.
We propose an unsupervised approach which requires no prior information about the characters in a movie. 
We first use a deep neural network based object detector that is trained on natural photographs to identify a set of initial character candidates.
These candidates are further pruned using saliency constraints and object tracking.
A character dictionary per movie is then generated from exemplars obtained by clustering these candidates.
we were able to identify both anthropomorphic and non-anthropomorphic characters in a dataset of forty-six animation movies with varying composition and character design.
Our results indicate high precision and recall of the automatically detected characters compared to human-annotated ground truth, demonstrating the generalizability of our approach.
We have made our assessment data and related code publicly available.