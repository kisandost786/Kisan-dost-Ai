# Kisan Dost - AI Crop Doctor
Final project for the Building AI course

## Summary
Kisan Dost is an AI app that helps farmers in Punjab, Pakistan to detect crop diseases by taking a photo of a leaf with a mobile phone. It gives instant advice in Urdu and Saraiki about the disease and its treatment. This helps small farmers save their crops, money, and time.

## Background
What problems does your idea solve? How common or frequent is this problem?
* Farmers in Muzaffargarh and South Punjab grow cotton, wheat, and sugarcane, but they lose 20-30% of crops due to late disease detection.
* Most farmers cannot afford an agriculture expert, and the nearest expert is often far away.
* Many farmers cannot read English, so existing apps are hard to use.

What is your personal motivation? Why is this topic important or interesting?
I come from Muzaffargarh, a farming area. I have seen my family and neighbours lose crops because they did not know the disease in time. I want to use AI to bring expert advice to every farmer's pocket, in their own language.

## How is it used?
Describe the process of using the solution.
1. Farmer opens the app and takes a photo of the affected leaf.
2. AI model classifies the disease - for example Cotton Leaf Curl, Wheat Rust, or healthy leaf.
3. App shows the result in Urdu/Saraiki with a voice message.
4. It suggests local, low-cost treatment and which pesticide to use or avoid.
5. If the case is serious, it suggests contacting the local agriculture officer.

Who are the users? In what kind of situation is the solution needed?
Users are small farmers, aged 25-65, who have a basic Android phone. It will be used in the field, even with low internet, so it should work offline.

## Data sources and AI methods
Where does your data come from?
Data will come from:
* PlantVillage open dataset - thousands of photos of healthy and diseased leaves.
* Photos collected from local farms in Muzaffargarh with help from farmers.
* Agriculture Extension Department Punjab - information about local diseases and treatments.

What AI techniques do you think will be helpful?
* Image Classification with Convolutional Neural Network (CNN) - like we learned in Neural Networks chapter.
* Transfer Learning using a pre-trained model like MobileNet, so it works on mobile phones.
* If the photo is not clear, we use data augmentation to make the model robust.

## Challenges
What does your project _not_ solve?
* It cannot solve water shortage, bad seeds, or soil problems - it only detects leaf diseases.
* It may be less accurate if the photo is blurry or taken in dark light.
* It cannot replace a real agriculture expert for very new or rare diseases.

What limitations and ethical considerations should be taken into account?
* We must not give wrong pesticide advice. The app will show a confidence score and say "Please confirm with expert" if confidence is low.
* Farmer photos are private - we will not share them without permission.
* We must keep the app free and in Urdu/Saraiki, so poor farmers are not left out.

## What next?
How could your project grow and become something even more?
* Add weather prediction to warn farmers 3 days before a disease spreads.
* Add a marketplace to buy original seeds and pesticides.
* Add voice chatbot in Saraiki so illiterate farmers can just speak.
* Partner with local agriculture department to train the model on more local crops.

## Acknowledgements
* Elements of AI - Building AI course for inspiration
* PlantVillage dataset - open source data
* Agriculture Extension Department Punjab for disease information
