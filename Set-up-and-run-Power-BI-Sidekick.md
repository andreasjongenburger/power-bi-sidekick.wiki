# Power BI Sidekick

Use the external tool Power BI Sidekick to retrieve quick insights on the usage of many objects in your Power BI reports.
1. Measures
    * types (model/implicit/thin report)
    * usage (fields/filters/formatting)
2. Calculation groups
1. Bookmarks
1. A lot more

Hopefully useful for many alike Power BI developers, just check it out!  
See https://andreasjongenburger.com/ for an overview of use cases.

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
This will open a command line window that will walk you through the options.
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

### Closing remarks
1. If - when the powershell script is running - you get a warning that the file paths have too many characters, follow the instructions in this online article:  
https://www.howtogeek.com/266621/how-to-make-windows-10-accept-file-paths-over-260-characters/

1. I intend to extend this quick and dirty instruction in the near future.

1. Disclaimer: the tool only is tested on my projects, so no guarantee that it is flawless. Please let me know me if you find errors or run into trouble of any kind.

1. Coming soon: extra functionality to generate documentation in Excel. Main benefit being that it provides customer-friendly accessible sharing of documentation.

