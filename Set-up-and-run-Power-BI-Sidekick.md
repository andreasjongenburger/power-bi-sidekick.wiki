# Setup instructions (first version)
First make sure to **unmark** the ‘_Require user approval for new native database queries_’ option under `Options>Security>Native Database Queries`:  
![image](https://user-images.githubusercontent.com/30201838/159900028-9c958aaa-24dd-4a2e-bcb9-045396d9f523.png)
***
Download the files here and extract them in folder:
> C:\PBISidekickTemp

After **closing all Power BI files**, paste the json file into folder:
> C:\Program Files (x86)\Common Files\Microsoft Shared\Power BI Desktop\External Tools

That's it.

# Run Power BI Sidekick
Go to the External Tools tab in the Power BI Desktop and press the 'Power BI Sidekick' button:  
![image](https://user-images.githubusercontent.com/30201838/159908427-c35616ac-21d6-4d64-abb7-4f403dc00f54.png)
***
This will open a command line window that will walk you through the options. At this moment, there are two ways to use the tool. Option 1 is running the tool locally with pbix-files on your own device and option 2 is to connect to a dataset on Power BI Service (Premium or PPU). In the live connection scenario step 1 below is included:

### 1 Live connection with Power BI (Premium and Premium per user only!)
If the pbix-file has a connection with a Power BI dataset, the workspace name and dataset name are requested for. See bottom right of the PBI desktop window for the correct names:  
![image](https://user-images.githubusercontent.com/30201838/159910316-b330fe57-4cec-472d-95d7-1ec8a905e0c0.png)
***
If the datamodel is part of the pbix-file, this step is skipped.

### 2 Path pbix-file
Next a list of currently opened pbix-files (and files with the same name) are presented from which the right one must be selected. This prevents typos, occurring frequently when requested to be filled in manually by the user.  
Type the number of the file that is under evaluation and press Enter.

### 3 Evaluate current file only or multiple files (live connection scenario)
It's possible to evaluate multiple (thin) reports that are connected to a single dataset. Press 1 to just regard this file, press 2 for evaluation of multiple files. Make sure that all files (and all files only) for evaluation are grouped together in the same folder as the current file.  

It is not required to really have a live connection active as long as the current file contains the dataset.

### 4 Open separate pbit-file or not
Press 1 for opening a pbit-file that will run the Power BI Sidekick evaluation. Always press 1 the first time.

Press 2 if you already have a Power BI sidekick file open, that you want to refresh based on the newly collected specifics. In this case press 'Refresh' in the Sidekick Power BI-file.

Finally, log in with the required credentials and wait for the Sidekick file to have completed refreshing. For live connection to a Power BI dataset use the standard Power BI Service login process. For a local pbix-file, connect with your current credentials. Just hit Connect:  
![image](https://user-images.githubusercontent.com/30201838/159937255-5d0f1072-a63b-4e96-a42d-e6c9b7f407bb.png)

Wait for the file to finish refreshing and start using the tools.  

For optimal usage I'd advice to publish to Power BI Service. Navigating is heavily based on clicking buttons, you can run different versions of the same report on different tabs and it is easy to create bookmarks for interesting findings that you want to discuss with colleagues/clients or reevaluate later.

### Additional remarks
1. If you don't like powershell's warnings about file paths being too long, follow the instructions in this article to eliminate them:
https://www.howtogeek.com/266621/how-to-make-windows-10-accept-file-paths-over-260-characters/

1. I intend to extend this quick and dirty instruction soon.

1. Disclaimer: the tool only is tested on my projects, so no guarantee that it is flawless. Please let me know me if you find errors or run into trouble of any kind.

1. Coming soon: extra functionality to generate documentation in Excel. Main benefit being it's customer-friendly accessible format.

