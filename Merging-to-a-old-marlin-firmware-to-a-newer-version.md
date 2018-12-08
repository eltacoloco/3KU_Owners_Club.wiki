## How To merge your existing marlin firmware/config to a newer marlin release: 

` I will go through the procedures for Windows and Mac sinces that's what I myself use, but the steps will still apply for linux you only need to find a program that works with linux. 
(This page is a work in progress, and will be updated)`
<br /><br /><br />

## Step 1:
### WIndows
1. Install your preferred data comparison software, I like to use WinMerge which you can download here: [winmerge.org](http://winmerge.org/downloads/?lang=en) 

### Mac
All newer Mac OS have a program built in for data comparison called `"FileMerge"` , which I myself really like, so you don't need to install any 3rd party programs but there are other applications out there if you prefere. 
<br />
![Apple_FileMerge](https://i.ibb.co/gRm4gD4/File-Merge.png)
<br />
1. Start the application `FileMerge` (or your prefered application).
2. You will nov get a popup windows with 2 search paths, one Left and one Right, I prefer having the new firmware on the Left and the old firmware i'm comparing with on the Right, but it dosn't mather just use it as you prefeer.
![](https://i.ibb.co/Gtzc7yj/File-Merge-compare-files-popup.png)
 
3. Press the "Left" button and navigate to the `Configuration.h`file in the folder you downloaded with the new marlin firmware, or enter the full search path to the file manually in the textbox. 
4. Press the "Right" button and navigate to the `Configuration.h` file in the folder with the old firmware you want to upgrade from. 
5. Press the button "Compare".
6. You will now get a new window with the 1st configuration.h file on the left and the 2nd configuration.h file on the right. 
The program will automaticaly mark the diferrences betwen the files and to jump to the next difference simply press **⌘+↓** on the keyboard and to jump back to the previous difference press **⌘+↑** on the keyboard.
7. If you are upgrading from an old firmware like the Marlin 1.0.0 to the new 1.1.9 there will be a lot of new functions and it will take some time comparing the files, try avoiding to activate/config the new functions before you have made and tested a working config. If you are upgrading from a newer marlin release like the 1.1.6 or 1.1.8 then it will go pretty fast with the comparing since the differences will not be that big and there won't be to many new functions. 
8. Now just compare the 2 configuration.h files and adjust the new configuration.h to correspond with the settings you had in your old firmware. 
9. Save the file.

10. Now do the same with `Configuration_adv.h` & `pins.h` as you did with the `Configuration.h`files.
11. Make shure you have saved everything and then upload your new firmware to the printer and test so everything works as it should. 


> 12. (Optional) Now that you have a new working firmware you can start looking att all the new functions and add all the ones you want one by one, but test the firmware after each new function you add, or else it can be really hard time with troubleshooting.
