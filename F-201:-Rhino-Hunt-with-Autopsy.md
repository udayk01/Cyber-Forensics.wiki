# Scenario
> The city of New Orleans passed a law in 2004 making possession of nine or more unique rhinoceros images a serious crime. The network administrator at the University of New Orleans recently alerted police when his instance of RHINOVORE flagged illegal rhino traffic. Evidence in the case includes a computer and USB key seized from one of the University's labs. Unfortunately, the computer had no hard drive. The USB key was imaged and a copy of the dd image is the case1.zip file you've been given.
> In addition to the USB key drive image, three network traces are also available these were provided by the network administrator and involve the machine with the missing hard drive. The suspect is the primary user of this machine, who has been pursuing his Ph.D. at the University since 1972.

## Verifying the Hash Value
### F 201.1: SHA1 (5 pts)
> Verify that the MD5 value matches the value shown below. If it does not, re-download the evidence file.

> The flag is the first portion of the SHA1 address, covered by a green rectangle in the image below.
![image](https://github.com/udayk01/Cyber-Forensics/assets/52235763/e853cebe-229f-4661-b097-c405dab12e65)

> As we can see the MD5 value matches 

![image](https://github.com/udayk01/Cyber-Forensics/assets/52235763/7e86aa80-629d-4d95-a3e7-12e019fde663)

>The first flag- first position of the SHA1 Address

![image](https://github.com/udayk01/Cyber-Forensics/assets/52235763/36036e69-eaa8-44bd-a081-fd8f0662197a)

>> FLAG - a46f

# Unzipping the Evidence File
> Right-click the case1.zip file and click "Extract All...". Click the Extract button.

![image](https://github.com/udayk01/Cyber-Forensics/assets/52235763/b88341d7-bb0c-4382-a019-4e48d17fa5d0)

# Creating an Autopsy Case
Launch Autopsy. In the Welcome box, click "New Case".
Make these selections:
* Case Name: Name your case F201
* Base Directory: Select your Documents folder and click Next.
* Assign it a case number of F201 and click Finish.
* In the "1. Select Host" page, click Next.
* In the "2. Select Data Source Type" page, accept the default of "Disk Image or VM File" and click Next.
* In the "3. Select Data Source" page, click Browse, navigate to the RHINOUSB.dd file, and double-click it. Then click Next.
* In the "4. Configure Ingest" page, click the "Select All" button and click Next.
* In the "5. Add Data Source" page, Click Finish.
When the data file is imported and processed, in the left pane of Autopsy, expand the containers to see the Images and "Deleted Files", as shown below.

![image](https://github.com/udayk01/Cyber-Forensics/assets/52235763/d308f0e3-f9e7-4e7a-a069-b19ac6037d35)




