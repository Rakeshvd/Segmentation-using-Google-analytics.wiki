# Segmentation using Google analytics

**Product: The Google Merchandise Store.**

The Google Merchandise Store is an e-commerce site that sells Google-branded merchandise.

Typically a user's online shopping experience looks like this:

![source: Shopify](https://images.ctfassets.net/17o2epk8ivh7/lX31zXuBX6vEMOm90PvKY/153c0f56b33e0c1aa7dfa518bbb708e8/Customer_journey_layers.png?q=90&w=1646)

## What is user segmentation?

It is the process of separating users into distinct groups, or segments, based on shared characteristics.

## Why does user segmentation matter?

User segmentation helps organizations understand their user base. While no two users may be alike, groups of similar users can expose the attributes common to a company’s most successful customers. 


## Segmentation in Google Analytics:

### 1. Custom
Steps to create custom segments:
1. Click on "Audience" under "Reports" present on the left side

<img width="960" alt="image" src="https://user-images.githubusercontent.com/19198181/219617259-c24b4d79-5343-42e9-a40d-a9a843e3fe64.png">


2. Now click on "Overview"

<img width="959" alt="image" src="https://user-images.githubusercontent.com/19198181/219617490-215fe48a-f0b6-4e87-9dd5-60c8025c2601.png">


3. Click on "Add segment"

<img width="959" alt="image" src="https://user-images.githubusercontent.com/19198181/219618152-54e49fba-a17c-400a-b7e8-3b49bbab1763.png">


4. Click on "+NEW SEGMENT"
Notice the "All user" segment selected by default.

<img width="959" alt="image" src="https://user-images.githubusercontent.com/19198181/219617958-76760851-d9ce-42e7-b76b-18ebe13f61d8.png">


5. Click on "Conditions"

<img width="959" alt="image" src="https://user-images.githubusercontent.com/19198181/219618804-1c144487-15ba-4af2-a74c-a59f963a151c.png">


Here you can add conditions for your custom segmentation. Give a name and click on Save. 


a. Sessions started from social media campaigns:
In the "Conditions" section:

i. Filter by Sessions. Under the drop-down below "Sessions" search for "Source" and select it

<img width="960" alt="image" src="https://user-images.githubusercontent.com/19198181/219619521-bd6aca65-682a-4a6e-9b13-59bc100cc4e4.png">


Source shows where users were before seeing your content, such as a search engine or another website. 

ii. Select "contains" and enter the name of the social media. This name must be the same as what is present in the UTM code.

UTM (Urchin Tracking Module) codes are snippets of text added to the end of a URL to help you track where website traffic comes from if users click a link to this URL. The UTM code contains the "source" tag (eg: facebook, twitter, etc) using which google analytics can figure out where did the user come from. This tagging can be done manually or automatically.
You can learn more about it here: https://support.google.com/analytics/answer/11242870

<img width="959" alt="image" src="https://user-images.githubusercontent.com/19198181/219619982-9966f1bc-0b5c-43ec-abc0-fc7cdd71fb02.png">

<img width="957" alt="image" src="https://user-images.githubusercontent.com/19198181/219623425-191624af-c6fe-4bb3-91c3-3a9dc5b6a3cc.png">


iii. Similarly add the names of all social media you have used in your campaign by selecting "OR". Give a name to this segment and click on Save.


<img width="949" alt="image" src="https://user-images.githubusercontent.com/19198181/219624580-a6055440-7f23-49d4-8a73-599c9f61ceb1.png">


This is how we create a segmentation of users who came to the site through social media. 


b. Users who visited the site and made a purchase.
In the "Conditions" section:

i. Filter by "Users" 

<img width="956" alt="image" src="https://user-images.githubusercontent.com/19198181/219634107-d1b267ce-4839-4f15-bcec-68cddda1c7c4.png">


ii. Select "transactions" per user > 0:

<img width="958" alt="image" src="https://user-images.githubusercontent.com/19198181/219634387-2206abb4-1c1e-48f5-8b8f-d15715be45ee.png">


iii. Give a name "Made a Purchase" and save the segment.


<img width="953" alt="image" src="https://user-images.githubusercontent.com/19198181/219634737-64acf00d-12a7-4374-ad4e-60b0c19e6760.png">

c. Sessions started from a referral program
Here again, we make use of UTM. We need a add a medium as "referral" in the URL.

i. Filter by Sessions. Under the drop-down below "Sessions" search for "Source" and select it

ii. Select "contains" and enter the name of the social media. This name must be the same as what is present in the UTM code.

<img width="953" alt="image" src="https://user-images.githubusercontent.com/19198181/219636229-637f972b-8f5b-4646-aee8-10bbf9d0f0db.png">


### 2. Pre-defined segments

## Some useful pre-defined segmentation available in Google Analytics

### 1. Demographic
If the user is logged into their google account, google analytics captures age and gender of the user.
This can be helpful in showing targeted products to users of certain age and gender.
a. Age:
We can categorize users into different age brackets including 18-24, 25-34, 35-44, 45-54, 55-64, 65+ 

<img width="960" alt="image" src="https://user-images.githubusercontent.com/19198181/219637403-34db84fa-0f08-4b5d-a509-53ac7abbbc72.png">


b. Gender:
Male/ female

<img width="956" alt="image" src="https://user-images.githubusercontent.com/19198181/219637584-d1227a85-f308-4437-b238-03e7204c883a.png">



### 2. Geographic
a. Location:
Analytics provides a number of geographical dimensions, such as City, Country, Continent, etc. The values for these dimensions are automatically derived from the IP address of the hit.
Location information is provided in terms of Country, City, Continent, Sub Continent

<img width="954" alt="image" src="https://user-images.githubusercontent.com/19198181/219637921-396dc8a3-9cb1-4d49-90a7-f86d718f5cf4.png">


b. Language:
User's language settings in their web browser are used to determine their preferred language

<img width="959" alt="image" src="https://user-images.githubusercontent.com/19198181/219637719-f1895496-420b-48bf-9024-c4908da19fe9.png">


### 3. Behavior
a. New vs returning
Users can b divided not:
i. New user: first-time user i.e. users who have never been to your website.

ii. Returning user:  Returning user is the user who has visited your website before. There is more chance of this type of user becoming your loyal customer than the new users. 

<img width="952" alt="image" src="https://user-images.githubusercontent.com/19198181/219638064-146f0a62-cd30-4366-8702-172c427e30ea.png">



b. Frequency and recency
Frequency refers to the number of times a visitor visits your website within a set time frame. The more frequent a visitor is, the higher the odds of him/her being a loyal customer. 

Recency is defined as the number of days that have passed since the visitor last landed on your website. Usually, those who have purchased recently would more likely purchase again compared to someone who went cold for several months.

<img width="958" alt="image" src="https://user-images.githubusercontent.com/19198181/219638206-eac8aaa5-8ea6-4c4f-9039-b677cd45d534.png">


c. Engagement
Engagement is measured through the "Session Duration Bucket". This is the length of a session in seconds. A session lasts as long as there is continued activity.

<img width="960" alt="image" src="https://user-images.githubusercontent.com/19198181/219638322-00816df3-e4a4-479f-ab53-cc390923c0e3.png">


### 4. Technology
a. Browser 
The browsers used by visitors to your website or app.

<img width="960" alt="image" src="https://user-images.githubusercontent.com/19198181/219638531-99249654-7d64-4f17-9495-316159f0cad7.png">


b. OS
The operating systems used by visitors to your app or website. Includes mobile operating systems such as Android.

<img width="957" alt="image" src="https://user-images.githubusercontent.com/19198181/219638666-10cc69e1-4c1b-4f4f-80c4-9b712e1ff3f0.png">


c. screen resolution
The screen resolution of the user's monitor.

<img width="960" alt="image" src="https://user-images.githubusercontent.com/19198181/219638748-c2dbd2ac-2627-42dc-95c9-265daf077ea9.png">


### 5. Mobile device
The branding, model, and marketing name (Samsung, Apple, Google, etc) used to identify the device.

<img width="955" alt="image" src="https://user-images.githubusercontent.com/19198181/219638913-cc77dcd5-9dc0-4407-8bd2-2ca6af751e8a.png">



Resources:
https://support.google.com/analytics/answer/3123951?hl=en#zippy=%2Cin-this-article
