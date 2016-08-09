# Setting up the Development Environment with Eclipse  
This page is to ensure that the developer will always start off with the same development environment. However, this is only based on my experience in using Eclipse Luna (personal preference) on Windows 10 (64-bit). 

## 1. Download Eclipse, extract contents and place in location of your preference.
## 2. Download the LeapMotion V2 SDK from [here](https://developer.leapmotion.com/v2).
## 3. After starting up Eclipse, Select _New_ > _Java Project_.
## 4. Name the project name to your preference then select _Next_. NOTE:The final product's name should be 'LeapMotionTree'.
## 5. In Java Settings, go to the 'Libraries' tab and select _Add External JARs_.
## 6. Navigate your computer and open the _LeapJava.jar_ (under LeapSDK\lib\).
## 7. Expand LeapJava.jar by pressing the little triangle on the left. Highlight _Native library locations: (None)_ and click _Edit_.
## 8. Set the Location path to LeapSDK\lib\x64 using _External Folder..._.
## 9. Click _Finish_.