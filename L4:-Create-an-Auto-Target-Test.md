|Level|Beginner|
|---|---|
|**Time**|**15 mins**|

## What is Auto Target?
Auto-Target uses advanced machine learning to select from multiple high-performing marketer-defined
experiences, and serves the most tailored experience to each visitor based on his or her individual customer profile
and the behavior of previous visitors with similar profiles, in order to personalize content and drive conversions

### How can we enable it?
On step 2 (Targeting) of the AB testing workflow, you have the option of changing your traffic allocation to Auto-target for personalized experiences. Selecting this option enables the systems to leverage Sensei machine learning to personalize a visitor’s experience based on their current Target visitor profile.
![mobile-l3-autotarget-select](https://raw.githubusercontent.com/adobe-target/mobile/master/wiki-images/mobile-l4-auto-target-select.png)


![mobile-l3-abtest-story](https://raw.githubusercontent.com/adobe-target/mobile/master/wiki-images/mobile-l3-abtest-story.png)

### Step 1 : Your unique user number

Make sure you know your unique user number. Your unique user number is on the paper on your work station. If you don't have one, please inform the instructor or one of the teaching assistance. 

### Step 2 : Create your Target location

2a. Open Xcode and navigate to ATViewController.m

![mobile-l3-navigate](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-navigate.png)

2b. Scroll down to the method with the name - (void)ATActivity. The code to create a Target Location is already in place. This snippet makes a call to the Target server and gets the content for that particular location. **All you have to do is uncomment the code.**

* Go to line #28 and delete "/*".
* Go to line #47 and delete "*/".

After you delete line #28 and #47, your method should look like this

![mobile-l3-uncommen-method](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-uncomment-method.png)

2c. Here `a1-L750-at` is the name of the target location. **Replace a1 with your unique user number.** 

![mobile-l3-replace-user-number](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-replace-user-number.png)

2d. Hit **Cmd + S** to save the file.

### Step 3 : Create your A/B test in the Target UI

3a. Go to the Target UI. 

3b. Click the blue 'Create Activity' button and then select A/B Test

![mobile-l3-create-ab](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-create-ab.png)

3c. Select the 'Form' option and click Next

![mobile-l3-select-form](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-l3-select-form.png)

3d. Rename your activity. Prefix your activity with your user number followed by L750. (Eg: K7-L750-AT). 

****
![](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/icon-warning.png) Since all the participants are sharing the same account, it is very important to add the prefix (Eg: K7-L750) to all your activities
****

![mobile-l4-rename-activity](https://raw.githubusercontent.com/adobe-target/mobile/master/wiki-images/mobile-l4-auto-target-rename-activity.png)

3e. Select or type your location in the box. If your location isn't showing up in the dropdown, that is alright. 

![mobile-l3-type-location](https://raw.githubusercontent.com/adobe-target/mobile/master/wiki-images/mobile-l4-auto-target-create.png)

3f. Click on the small arrow after 'Default Content' and select 'Change Offer'. This will open a dialog. 
Select create HTML Offer from the dialog.

![mobile-l3-content](https://raw.githubusercontent.com/adobe-target/mobile/master/wiki-images/mobile-l4-auto-target-change-offer.png)

3g. Give a meaningful name for this experience (eg: Travel To Canyon Offer) so that it is easy to review. 

![mobile-l3-rename-experience](https://raw.githubusercontent.com/adobe-target/mobile/master/wiki-images/mobile-l4-auto-target-rename_experience.png)

3h. Click on 'Add Experience' and repeat steps 3f and 3g to add your 5OFF and New Hero Image experiences. After you complete this step, your screen should look like this

![mobile-l3-rename-experience](https://raw.githubusercontent.com/adobe-target/mobile/master/wiki-images/mobile-l3-add-all-experiences.png)

3i. Click 'Next' and review your test setup and select 'Auto Target'

![mobile-l3-review-target-screen](https://raw.githubusercontent.com/adobe-target/mobile/master/wiki-images/mobile-l3-review-auto-target-screen.png)

3j. Click 'Next' to go to the Goal & Settings screen. On this screen, select 'Adobe Target' as your reporting source. 

Select Viewed an mbox > conversion > order-complete

![mobile-a1-review-target-reporting](https://raw.githubusercontent.com/adobe-target/mobile-lab/master/wiki-images/mobile-a1-review-target-reporting.png)

In this lab exercise, we are using Target as a reporting source. 

3l. Click 'Save' and wait a few seconds for the activity to sync. Once it syncs, click on Activate

![mobile-l3-activate](https://raw.githubusercontent.com/adobe-target/mobile/master/wiki-images/mobile-l3-activate.png)

### Step 4 : Verify your AT Test

4a. Go to Xcode and press the play button. 

4b. Target will now randomly assign you into one of the three test experiences. Tada! You've successfully created your first AT test. I got the 15% Off coupon. What did you get?

![mobile-l3-review-test](https://raw.githubusercontent.com/adobe-target/mobile/master/wiki-images/mobile-l3-review-test.png)