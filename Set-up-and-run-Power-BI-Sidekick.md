# Setup instructions
First make sure to **unmark** the ‘_Require user approval for new native database queries_’ option under `Options>Security>Native Database Queries`:  
![image](https://user-images.githubusercontent.com/30201838/159900028-9c958aaa-24dd-4a2e-bcb9-045396d9f523.png)
***
Download the files here and extract them in folder:
> C:\PBISidekickTemp

After **closing all Power BI files**, paste the json file into folder:
> C:\Program Files (x86)\Common Files\Microsoft Shared\Power BI Desktop\External Tools


Next, open the 'CollectInputPBISidekick.ps1' file in your favourite text editor (e.g. Notepad++) and provide the folder path where to search for Power BI pbix-files. All subfolders will be included in the search action.

![image](https://user-images.githubusercontent.com/30201838/163265576-ca86b0d2-6ef9-4c12-ba69-fc1c8a219f18.png)
***
If you have many pbix-files on your device, you may want to specify multiple paths to speed up the search time. In the example above there are 2 paths ( of which one is commented out). Make sure multiple paths are comma separated. 

Save and close the ps1-file. 

That’s about it for preparations.


# Run Power BI Sidekick
***
[EDIT: 07 Jan 23] The walk-through in Powershell is renewed!

See 3-minute video for the improved version including a connection with the Power BI Rest API. 

Click on image below to go to the Youtube video:

[![youtube4scenarios](https://user-images.githubusercontent.com/30201838/211135299-9650a018-41cb-475e-ba38-621587e68a52.png)](https://www.youtube.com/watch?v=7uSdAEiARcM)

The description below will be updated as soon as possible.
***
After opening the Power BI Desktop file that you want to evaluate, go to the External Tools tab and press the 'Power BI Sidekick' button:  
![image](https://user-images.githubusercontent.com/30201838/159908427-c35616ac-21d6-4d64-abb7-4f403dc00f54.png)
***
This will open a powershell window that walks you through the options (see section 'Powershell problems' below if the powershell window is not working). At this moment, there are two ways to use the tool. Option 1 is running the tool locally with pbix-files on your device and option 2 is to connect to a dataset on Power BI Service (Premium or PPU). In the live connection scenario step 1 below is included in the walk through:

### 1 Live connection with Power BI (Premium and Premium per user only!)
If the pbix-file has a connection with a Power BI dataset, the workspace name and dataset name are requested for. See bottom right of the PBI desktop window for the correct names:  
![image](https://user-images.githubusercontent.com/30201838/159910316-b330fe57-4cec-472d-95d7-1ec8a905e0c0.png)
***
If the dataset is part of the pbix-file (option 1), the first step is skipped.

### 2 Select path and name pbix-file
The path and name of the pbix-file are required to retrieve report information. To avoid typos through manual input by the user, a list is presented of currently opened pbix-files (and files with the same name). Select the right file by its number in the list and press Enter.


### 3 Evaluate current file only or multiple files (live connection + thin reports scenario)
It's possible to evaluate multiple (thin) reports that are connected to a single dataset. Press 1 to just evaluate the current file, press 2 for evaluation of multiple files. Make sure that all files (and all files only) for evaluation are grouped together in the same folder as the current file.  

It is possible to simulate the multiple files scenario by running Power BI Sidekick from the pbix-file with the dataset, placing the thin reports in the same folder and press 2.

### 4 Open separate pbit-file or not
Press 1 for opening a pbit-file that will run the Power BI Sidekick evaluation. Always press 1 the first time.

Press 2 if you already have a Power BI Sidekick file open, that you want to refresh based on the newly collected specifics. In this case press 'Refresh' in the Sidekick Power BI-file.

Finally, log in with the required credentials and wait for the Sidekick file to have completed refreshing. For live connection to a Power BI dataset use the standard Power BI Service login process. For a local pbix-file, connect with your current credentials. Just hit Connect:  
![image](https://user-images.githubusercontent.com/30201838/159937255-5d0f1072-a63b-4e96-a42d-e6c9b7f407bb.png)

Wait for the file to finish refreshing and start using Power BI Sidekick.
***
### User experience
For optimal usage I'd advice to publish to Power BI Service. Navigating is heavily based on clicking buttons, you can run different versions of the same report on different tabs and it is easy to create bookmarks for interesting findings that you want to discuss with colleagues/clients or reevaluate later.
***
### Powershell problems
As you can read above, when you click on the PBI Sidekick button in the 'External tools' ribbon, a powershell window should open with a short walk through. If this is not working properly, maybe one of these suggestions may solve the problem.

1. If the powershell window pops up and disappears immediately, the powershell permissions probably are not set properly.

Open Powershell as administrator, by pressing the Windows-button and start typing 'powershell':

![OpenAsAdmin](https://user-images.githubusercontent.com/30201838/209313800-2439110b-5457-4c7d-82a8-48c4bc3e54bf.png)

Run the following command to see if the execution policy for current user is set properly. It should be _RemoteSigned_ : 

`Get-ExecutionPolicy -List`

![PolicyCurrentUserUndefined](https://user-images.githubusercontent.com/30201838/209314986-21d473ca-292a-40d8-8023-9e29a5914b26.png)

If not, run this command to change it:

`Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`

If you trust the file, enter 'y' and Enter:

![SetPolicyCurrentUserRemoteSigned](https://user-images.githubusercontent.com/30201838/209315134-3e190c8b-f3fa-440f-9ef4-eba879984790.png)

Now it should look like this:

![PolicyCurrentUserRemoteSigned](https://user-images.githubusercontent.com/30201838/209315277-d1f089d3-e683-4953-af75-2f3a671ac4cf.png)

Since the powershell script is downloaded from the internet, you might also have to unblock it (again, if you trust the file!):

`Unblock-File -Path C:\PBISidekickTemp\CollectInputPBISidekick.ps1`

Now it should run smoothly. If not, please let me know. Hopefully I can help out.


2. If the list of found .pbix-files is empty:

![EmptyListPBIXfiles](https://user-images.githubusercontent.com/30201838/209319520-6cbf0952-e905-4b80-96fd-28bea71bb39d.png)

Make sure to save the file in a folder that's included in the path(s) that you provided in the 'CollectInputPBISidekick.ps1' file (see in the first step after downloading the files above).
***


### Additional remarks
1. If you don't like powershell's warnings about file paths being too long, follow the instructions in this article to eliminate them:
https://www.howtogeek.com/266621/how-to-make-windows-10-accept-file-paths-over-260-characters/

1. I intend to extend this quick and dirty instruction soon.

1. Disclaimer: the tool only is tested on my projects, so no guarantee that it is flawless. Please let me know me if you find errors or run into trouble of any kind.

1. Coming soon: extra functionality to generate documentation in Excel. Main benefit being it's customer-friendly accessible format.

