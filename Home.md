Welcome to the AI-Basics wiki!
	Executive Briefing: Artificial Intelligence (AI)
	Computer Vision 
	2 Types : a. Classical and b. Deep Learning
	
Classical CV relies on prebuilt libraries of features. Classical algorithms work best for object detection and work fast with great accuracy
Deep Learning : CNN 
Neural Network - Learns without pre-programming 

Various application of images : 
1. Image classification : Groups images in different category. Is it cat or is it dog ?? 
2. Image segmentation : It partitions images into multiple regions or pieces to be examined separately. Example : Skype blurred the background from object    
3. Object detection : Advance object detection can recognize multiple objects in one image. Draq boxes around them. 
4. Object tracking : tracking any detected objects following some criteria like where is this pedestrian going? Car Collision detection of ahead.
5. Image Generation : like 3d images to 2d generation in google map. 
6. Edge detection : Identifies the outer edges of an object to better identify what's on the image 
7. Face Detection : What should be the camera focus on, how many faces are on the image, 
8. Facial Recognition : Identifies specific individuals. Tagging feature in image 
9. Optical character recognition OCR : Scanned in documents from hand written objects. 
10.Pattern Detection : recognize repeated shapes, colors, visuals and other indicators and images. Example : QR Scan 
11.Feature Matching : type of pattern detection that matches similarities to images and help group them together         


Deep Learning : 
Deep Learning is family of machine learning methods based on artificial neural networks
2 parts here, 
>> Machine Learning. This is discipline within AI that teaches computers how to make predictions based on data. 
>> Artificial Neural Network. Scientists trying to mimic human brain analysis type thing on machine. There is no specific framework for it. 
Deep Neural Network can work for it :  It learn on its own. 
How it learns ? Observing the data (like dogs has this, cat has that), and comparing the labels. Drawback is it requires lots of data.
If Deep learning learns by itself, why do we need Data Scientists or Machine Learning Engineers to build Deep Learning Algorithms? 
- Input layer with X Neurons | Hidden layer with Y Neurons | Output Layers with Z layers = Deep Neural Network.
- There might have different hidden layers with different Neurons. So these ways that different Neural Networks are constructed, called Architectures.
- Finding the right Neural Network Architecture is actually a very creative process. That's why ML Engineers and Data Scientists who build Deep Learning Algorithms are in high demand. Ones, suitable architecture is set up, algorithms do the rest of things. 
 
How Neural Network works under the hood : 
- Neural Networks have memory, which is effectively weights within these neurons. 
- When u hear Neural Networks r being trained, what is being trained are the weights in this neural network.
So basically the input layer is used as a weighted sum in each one of these neurons in the middle layer. And that's how the middle layer neurons are calculated. 
And then the final output layer is a way to add some of the neurons in the middle. 

- When performing a training part of neural network, we have lot of supervised data, like Images of dogs and cats. So we input the images as vectorized format to Input layer. 
Any Images can be broken down into basic numbers like ones and zeros (1,0) and so on. We take those numbers and put them into a vector. The vector might be like one hundred thousand 
years long. No problem. So we put them to input layer, then they go through the neural network and the output is either a dog or cat.   
Now if the output matches with the real Image level like its Dog and predicted as dog, its ok, if its not, then the weight has to be modified. Its call Back Propagation. 
So we need huge data to train like ten or hundred of thousands of data. So after a long time with many many iterations, you will get a neural network that is tailored to predicting or assessing whether an image is a dog or a cat. This is the way it learns to recognize certain feature of the image.    

AI encapsulates ML. ML encapsulates Reinforming Learning, Natural Language Processing, Computer vision. 


Reinforcement Learning : 
There are 3 main groups in Machine Learning. Unsupervised Learning, Supervised Learning, Reinforcement Learning.
1. Unsupervised Learning is used for discovery of new patterns. Example : Clustering the customer into groups based on their similarities. The ouput is suggested groups did not exist but suggested by machine. 
2. Supervised Learning is teach a machine to search and identify patterns that we have seen before. Example : Classification of pictures of dogs and cats into two categories. 
First we show the algorithm thousands of already labeled images so it can extract the features that are essential to dogs and cats. After this the algorithm will be able to categorize new images as either dogs or cats. 

The difference between supervised and unsupervised learning here is to provide some already labeled image to machine (for supervised learning)

3. Reinforcement Learning : an area of machine learning where an imaginary agent or the computer (in our case), is being presented with a problem and is being rewarded with a plus one for finding a solution  or punished / minus one for not finding a solution. 
Reinforcement learning is the future of the AI. Coz in many situation where human can't level data effectively. So you have to learn from rewards. 
Reinforcement learning does not require large leveled dataset. 

NLP (Natural Language Processing) :
2 Components : Natural Language Understanding and Natural Language Generation 
NLP is interactions between computers and human natural languages. 
2 types of data exists : Structured data and unstructured data. 
Structured data : Data that has a predefined format like spreadsheets, tables and databases. 
Unstructured data : Data that does not follow a predefined specific format. like emails, chats, blogs, books, audio files, video files and Images 
We human use unstructured data. 
Natural Language Understanding : Mapping the given input from Natural Language into formal representation and analyzing it. 
If the input is in the form of audio, then speech recognition is applied first to convert it into text. Then hard part starts as interpreting the meaning of the text.
Human language is complex, some words meaning different based on the context. Here Advance Machine Learning models such as Googles State of the the Art (BERT) come to interpret the meaning. previously this algorithm works as hard code like if else way, Now their model calculate probabilities of the meaning of a word or sentence. Means, use context of the whole sentence to understand the meaning. Once the meaning is extracted, it is categorized and the input is classified. Here we need NL Generation required, where it can produce meaningful phrases and sentences in the form of Natural Language. 
Some application needs both Understanding and Generation both, some application can works with just one. 
Speech recognition and speech generation only come to play if there's audio involved.

Few Applications of NLP : 
1. Sentiment Analysis - make you understand about how users feel about your company or Product. 
2. Speech Recognition - to convert audio into text for further processing 
3. Chatbots - Provide 24/7, 365 days a year customer support application 
4. Machine Translation - Reaching new markets with minimum investment like translating a language 
5. Autocompleting Text - To increase employees efficiency through a centralized knowledge based like Gmail auto complete 
6. Spell Checking - To make sure documents don't contains error 
7. Keyword Search - To locate relevant information faster across all data facilities increasing efficiency 
8. Advertisement Searching - What you search anything on google, you will get that particular ad 
9. Information Extraction - To extract the essence from large volumes of unstructured data. 
10. Spam Detection - To clean your email inbox 
11. Text Generation - To create new text for example, client contracts, research documents, training materials and so on.
12. Automatic summarization - To add summaries to existing documents 
13. Question Answering - To answer specific questions disparate (different) information sources. 
14. Image Captioning - To annotate images 
15. Video Captioning - Videos can take a long time to watch, so sometimes its faster to extract information from them in the form of text and then process it further using NLP techniques like summarization 

Robotic Process Automation : 

Practice of using easily programmable software to handle highly repetitive, high volume tasks. 
5 key risks for RPA : 
1. Lead by IT Ppl, not the business ppl 
2. Targeting wrong process 
3. Change management 
4. Automating too much 
5. Trusting only the skills and not the exp of RPA consultant 

 