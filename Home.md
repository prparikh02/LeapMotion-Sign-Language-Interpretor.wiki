# Title: Sign Language _Leaps_ to English

##  Proposal

**Members**:
[Nicholas Frost](https://github.com/nfrost2),
[William Grant](https://github.com/williamgrant95),
[Parth Parikh](https://github.com/prparikh02),
[Kien Nguyen](https://github.com/kiennguyen94)

**Background**:
American Sign Language is one of the most popular non-English languages used today in America.  A valuable device would be able to translate sign language into spoken words to ease the communication barrier between people who only know sign language and people who only know English.  Microsoft has demonstrated a sign language interpreter using its Kinect product, though the device had trouble identifying all the fingers. We intend to use the [Leap Motion](https://www.leapmotion.com/) device to make a sign language interpreter.  We find Leap to be more desirable as it focusses on only finger/hand movements while the Kinect attempts to encompass the entire body.  Further, Leap offers advantages including a smaller more portable device, a lower price, and it's ability to work on the three major operating systems.  We know of no existing solution to sign language interpretation using Leap Motion. We will be attempting to utilize neural networks and deep learning in addition to traditional machine learning methods to build the interpreter. Instead of using images of hands, we want to use XYZ coordinates of fingertips as our raw input data. Once we can recognize letters, we will then attempt to move to words and sentences and possibly be able to send simple commands to a personal assistant like Alexa.

**Minimum Working Prototype**:
Using Leap Motion tracking data and machine learning techniques (potentially recurrent neural networks and convolutional neural network), our software will be able to recognize the alphabet in American Sign Language.  This will further include a basic user interface that will have the visual representation of the letter pop up on a monitor after the Leap Motion device detects a sign.

**Possible Features**:
Recognize alphabet in ASL (minimum working prototype)
Put together series of letters to form words (and eventually sentences)
Actually learn ASL word signs and comprehend sentences. We will choose a related subset of words e.g. greetings, commonly used phrases
Personal Assistant integration (Amazon Alexa, Google Home, Microsoft Cortana, etc.)
Use sign language to send simple commands to a personal assistant
Wifi capabilities to Leap Motion device (laptop-free movement)
Upload trained neural to AWS (or another cloud service) and make remote calls

**Project Schedule**:  
Friday 1/27: Agree on weekly meeting time for students and for advisor and have approved proposal.  
Friday 2/3: Order and receive one (maybe 2) Leap Motion devices via mail.  
Friday 2/10: Collect data by recording 100+ samples of each letter of the alphabet (we may increase this number depending on our percentage accuracy after writing our algorithm).  
Friday 2/17: Map out software methodology approach including workflow, class structure, and breakdown of workload to group members   
Friday 2/24: Minimum working prototype complete   
Friday 3/3: Complete discussion of which additional features will be implemented    
Friday 3/31: Prototype and additional features 100% implemented and debugging completed   
Friday 4/14: Poster and write up complete   
Capstone Day  

# Requirements  
## Dependencies  
**Hardware:** We use a [Leap](https://www.leapmotion.com/) device.  
Python 2.7 with packages included in `requirement.txt`  

# Development   

## Setup  
Note: We suggest the use of Python virtual environments  

**V2 Tracking SDK**  
1. Download the V2 Tracking SDK (not Orion!) from [here](https://developer.leapmotion.com/sdk/v2).  
2. Install the .deb package corresponding to your machine architecture.  
3. Get started with some code samples in the `LeapSDK/samples` directory.

**Leap Device Connection**  
1. Connect Leap device via USB  
2. Run `sudo /usr/sbin/leapd`  (Linux only)
3. Run `LeapControlPanel` (or equivalent in your OS) to see Diagnostic Viewer 

## Coding Style
* Single quotes around strings
* Python 3-like printing and string formatting (e.g. `print('I am {} years old.'.format(22))`)
* Make a conscious effort to follow all PEP8 conventions

## Data Acquisition Pipeline
The `RawDataListener` object collects time series frames and takes on the job of writing to JSON output as `sample_{label}_{#}.json`.

## API
TODO