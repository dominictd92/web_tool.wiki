### Date: 4/30/2024 

Change [35cfe3f0286eecf4e1f9197f9b98c1e4fb8c47b7](https://github.com/dominictd92/web_tool/commit/35cfe3f0286eecf4e1f9197f9b98c1e4fb8c47b7)

Author: dominictd92

Changes:
- Removed Refresh Log button of Admin screen
- Changed automatic size of Admin tab
- Updated imports to reorder them and import exact functions and variables
- Used f'String' in place of str.format
- Used Tkinter Entry in place of ttk Entry
- Allowed a Webscrapper search file to be uploaded to the default directory
- Ensure the Webscrapper looks in the application directory for the search file. 
- Broken Hint and fixed it in the following commit
- Fixed the Webscrapper case-sensitive option that was not working (in the second followed commit)
- Completed the Clear, Delete, and Open log functionality
- Ensured the CollapsibleFrames start as collapsed within the parent. (Going to look at ways to allow for it to be done in the widget)


### Date: 4/16/2024 

Change [48324a82022a647002bb3ff2962a5446ec729516](https://github.com/dominictd92/web_tool/commit/48324a82022a647002bb3ff2962a5446ec729516)

Author: dominictd92

Changes:
- Created the ScrollableText object to enable vertical and horizontal scrolling on text fields, replacing Tkinter.ScrolledText since it only allows for vertical scrolling. 
- Create the CollapsibleFrame object to reduce redundancies and maintain style between uses
- Allowed users to save files within their own directories and names.
- Enabled users to open the directory the log file is in through a button. 
- Resized items for better appearance on Windows OS
- Enabled scrolling through mouse scroll on the canvas (notebook page)
- Reordered/reformatted areas of the code 

