Samrachana is designed to work with `json` files. A single file contains data for plotting, analysing, and displaying plots too. Since, this software is not intended to be used for fairly complex structures, making a similar json file in a text editor allows user to skip modelling part altogether.

_The current version crashes if the opened file has any missing data, thus editing json files should be done with utmost care._

### File Options

> **One and only one structure can be dealt with by one instance of the applicaion. Everything related to this structure is updated in a json format. Note that themes and preferences are not saved in the json file.**

> **You can have multiple frames or trusses in same structure and everything works as expected. But you can NOT have some frames and some trusses as the structure is analysed with single configuration.**

![file tools](assets/file_options.png)  
_Image: Tools to deal with json file in left side bar_

Even if you terminate Samrachana without saving, the last session is restored via _local storage_.

> **Once you clear the current json file, data is removed from local storage, and it is upto you to first save current structure before opening a new one. The application maintains no relation with the opened file once it loads all data in the local storage.**

> **It is better to name the file in a way to recognize it. For example, if you are modeling a frame to solve problem no 14 of chapter 3, name it as `frame-3-14.json`**

> **Once you analyse the structure and calculate diagrams, these operations are not required to be repeated when accessing the table or viewing the diagrams. However, if you update your structure, you should first analyse and calculate diagrams to refresh the stale data.**
