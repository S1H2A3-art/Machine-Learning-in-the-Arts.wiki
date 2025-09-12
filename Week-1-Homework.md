
## Responses to questions in _A People's Guide to AI_

### When you hear the words “Artificial Intelligence”, what are the first four things that come to your mind?

- consciousness
- simulation
- data
- algorithm

### Think about the devices and/or digital services you use daily. Write below a list of the top three that are present in your life.

- phone
- laptop
- headphone

### Have these things ever surprised you by guessing something about you that you didn’t expect? 

I recall numerous occasions when video streaming platforms guessed exactly what I was interested in looking up. This usually happens after I watch a video about a topic I hadn’t been exposed to extensively in the past, when I became curious about it and wanted to learn more. The search recommendations of these platforms happen to have magically predicted this sentiment of mine and knew exactly what I was interested in at that moment in time.

### Take a moment to see if you can identify what function AI plays in the following list.

| DEVICE OR DIGITAL SERVICE WITH AI | AI FUNCTION(S) | 
|--------|-----------------------------|
| Email inbox | - spam filtering <br> - writing suggestions | 
| Check depositing | - automated fraud detection <br> - automated customer interaction| 
| Texting and mobile <br> keyboards | - writing suggestions <br> - handwriting detection | 
| Netflix | - recommendation <br> - generative AI in film production| 
| Google (search function) | - protection from online threats <br> - google lens image dectector | 
| Social media platforms<br>(Instagram, Facebook,<br>Twitter, etc) | - friend suggestion <br> - ad/content recommendations | 
| Automated message systems | - AI assistant <br> - voice recognition | 

### What do we gain by having AI in our everyday lives?

AI is capable of automating tasks that were previously only performed by humans. Some of these tasks, like customer support, driving, organizing and analyzing data, are highly mentally exhausting due to their repetitiveness and demand for concentration and time. What we gain by having AI in our daily lives is precisely this liberation from unwanted labor so that we can spend more time and energy on things that are more rewarding and meaningful, such as interacting with other people, creating art, delving into intellectual explorations, etc.

### What do we lose by having AI in our daily lives?

AI becomes harmful when its development contradicts its original purpose of emancipating people from the hardships of repetitive, unhealthy labor. For instance, short-term video streaming platforms like TikTok or YouTube Shorts utilize AI algorithms to create a habit of passively consuming content, thereby increasing addiction. What it causes is a reversal in the roles of machine and humans, whereby humans become more like machines, indulging in the arbitrariness of the mechanical process of consumption, and machines, in their highest form of artificial intelligence, participate in truly significant and rewarding labor, such as generating art and developing intellectual insights.

### Use the prompts below to help design an AI system.

|| | 
|--------|-----------------------------|
| WHAT PROBLEM<br>ARE YOU TRYING<br>TO ADDRESS ? | As a person who has on average around 700 unread emails, I have always been worried that I might miss out on something important. | 
| HOW CAN AI HELP<br>SOLVE THIS ISSUE? | AI could help by filtering and analyzing the unread emails to sort them out into groups based on how urgent/important each message is| 
| WHAT ROLE WILL<br>HUMANS HAVE IN<br>ADDRESSING<br>THIS ISSUE? | The sorting and analyzing algorithm will have to come from user data. Otherwise, this program should be completely automated| 
| WHAT DATA DO YOU<br>NEED TO CREATE AN AI<br>TO HELP YOU ADDRESS<br>YOUR ISSUE? | - Data that analyzes the degree of urgency/importance of a message<br> - Data from the user about what they judge as important(based on what emails they usually read/ignore, how fast they respond to the email, etc) | 
| HOW WILL YOU<br>RESPONSIBLY GATHER<br>THIS DATA IN A WAY<br>THAT RESPECTS<br>INDIVIDUALS’ PRIVACY<br>AND CONSENT? | - keep the data protected and unaccessible to all people<br> - make sure to obtain the user's consent on collecting their data | 

### Use the box below to design your prototype system.

![Untitled Notebook (2)-2](https://github.com/user-attachments/assets/3e476ebf-b29c-4266-9761-625e5795a0ca)

## Image Classification Experimentation

<img width="1744" height = "400" alt="Artboard 1" src="https://github.com/user-attachments/assets/fe815e94-168a-4fa2-a12b-5df517a78f19" />

With this group of pig images, I aimed to investigate how lighting affects the accuracy of image recognition by varying the darkness/brightness of an image as a controlled variable. Based on the results, a very apparent linear negative correlation exists between the darkness of an image and the confidence level of the image recognition function. Despite uncontrolled factors like differing composition and texture, which may influence the result to some degree, it is likely true that the accuracy of the image recognition function is negatively affected by the simple fact of it being darker. This result is also reasonable because a darker image typically hides more details and conveys less information about the subject matter.

<img width="1314" height="920" alt="Artboard 2" src="https://github.com/user-attachments/assets/6e60c13b-31c3-4ad2-9853-37178f1dc936" />

With the helmet images, I wanted to test how color affects the accuracy of image recognition. From the first three results, we can infer that there isn't much of a difference in the program's ability to recognize the same object in different colors. The exception happens when more colors are added, in the case of image 5, when more textures are added, in the case of image 4, or when a color is actually tied to an essential property of the object or another object, in the case of image 6 where the program had a more difficult time deciphering the object probably because whiteness is a crucial property of an astronaut's helmet. 