## Unsupervised Discovery of Character Dictionaries in Animation Movies

![alt text](https://drive.google.com/uc?id=0B3ydbkt5jAUyLUUtc2hUWm5GdzQ "Schematic diagram of the proposed system")
##### *Schematic diagram of the proposed system for discovery of characters in animation movies*  

**What are character dictionaries for movies?**  
Automatic movie or multimedia content analysis requires audio-video diarization (i.e., *"who" appeared? and "when"*). For video diarization in particular, where the characters that appear on screen are not known, a key step is to provide a list of characters that form the *who appeared* component of the system.
We refer to such a list of characters specific to each movie *character dictionary*.  

**Why is it hard to obtain character dictionaries for movies?**  
Human face detection is the crux of character labeling methods for live action TV. Since human-characters can be uniquely identified by their faces, this method performs adequately well. 
But, such methods developed for human faces do not work for the digital animation genre. Animated characters, though mostly anthropomorphic (having human characteristics) are not always human-like in appearance. They can be fictional animals, inanimate objects or abstract in design  


In this project, we propose a novel approach to automatically discover characters that appear in an animation movie. Our proposed method is unsupervised in the sense that we do not train any aspect of our system with data from animated media content. Furthermore, we use no specific knowledge of the animators' design or the physical attributes of the animated characters, thereby ensuring that our system can scale and generalize through the whole spectrum of animated movie content.