### Requirement
* An old Windows laptop or desktop like this:<p>
![old laptop](https://user-images.githubusercontent.com/22040708/201389854-ded52d56-9f50-43ca-82fd-75cea5093998.jpg) 
 Or 
![slim desktop](https://user-images.githubusercontent.com/22040708/201390870-97ff86ac-27e7-4720-bc82-6c6b3118950d.jpg) <p>

* A USB modem ( prefer Conexant chipset) with voice features like this:<p>
![single port](https://user-images.githubusercontent.com/22040708/201390078-e5b6bb39-3f6c-48d8-b0d7-275027e45869.jpg) 
 Or 
![usb modem](https://user-images.githubusercontent.com/22040708/201390195-832a0c31-8853-4807-83e3-4c92cb1e88dc.jpg) <p>
* A splitter connects to your working telephone line, of course. <p>
![splitter](https://user-images.githubusercontent.com/22040708/201390392-fda64234-074c-4de0-bea3-7837587a369b.jpg) <p>
**But it's not like this:**<p>
![dsl](https://user-images.githubusercontent.com/22040708/201392316-7a923ca9-3211-4dee-9574-db3e898a95b7.jpg) <p>
You cannot use DSL port for this. The USB modem needs to connect to a regular phone line. <p>
The phone line from your VOIP box is OK, like the one here: <br>
![voip1](https://user-images.githubusercontent.com/22040708/201393642-5a876f33-449e-4f3a-bb4b-d794aa3f1ea5.jpg)
Or a router/modem with phone line like this: <br>
![Router-with-Phone-Jack](https://user-images.githubusercontent.com/22040708/201393963-40d192b8-379a-41b2-a1e4-87254f1855ae.png)

### Installation
1. Connect your usb modem to your laptop or desktop <p>
![modem to laptop](https://user-images.githubusercontent.com/22040708/201391342-b18469ad-a8f5-4d49-9eda-22b15b540789.jpg) <p>
The Windows should automatically recognize the modem and install its driver, and it should created a COM port for this modem.
If the driver was not installed, please install the driver with the accompanied CD or google the net for it.
2. Connect the telephone line from the splitter to the modem. <p>
![phone to splitter](https://user-images.githubusercontent.com/22040708/201394221-ddb002e9-aa21-434f-99cd-a7bbcb3eae96.jpg) <p>
If you are using USB modem with 2 ports, connect the line to the port marked "Line", not the one marked "Phone"
3. Set your Windows power plan to "High Performance" like below: <p>
![PowerPlan-Windows-Server](https://user-images.githubusercontent.com/22040708/201394722-2b872404-585d-4e83-aa60-28fef9ce6e05.png) <p>
As a precaution, you should also disallow Windows from turning off USB hub's power in Device Manager like this:
<img src="https://user-images.githubusercontent.com/22040708/201395357-30c73bcf-b8db-4fd2-9ed3-c1c2e7a66b51.png" width=500 /> <p>
But usually "High Performance" power plan already took care of this.
4. Now run the program "Spam Call Filter", if you run it for the first time, it will ask you for the COM port that the modem uses.
A computer usually has a couple or more COM ports. Don't worry about it, just choose one and the program will tell you if that's a valid modem port. <p>
<img src="https://user-images.githubusercontent.com/22040708/201398375-fe676626-0913-4343-b3b1-7fb00218c4e1.png" width=500 /> <p>
After that, go back to the "Phone Calls" tab, if you see things like this, you are doing fine. <p>
<img src="https://user-images.githubusercontent.com/22040708/201396240-ea9de35e-877f-40d6-808a-cf682c85437a.png" width=500 /> <p>
You can also check out some details in the "Log" tab: <p>
<img src="https://user-images.githubusercontent.com/22040708/201396645-2e26f527-32ca-433f-b0e9-8015524b88a8.png" width=500 /> <p>

If everything seems fine, you can click on "Start Monitor" to start to let the program to monitor your calls.





