The System Supports 3 Kind of Rules:

- Action Rules
- Label Rules
- Custom Host Rules

## Action Rules
Action Rules control if the Host is either added to Folder or ignored.
The System internally adds the outcome of all matching rules to a chain, and therefore you can break this by opting "Last Match" in the config. But this is for future use, the Checkmk Target always uses the first found outcome, even when multiple rules match. 

<img width="663" alt="grafik" src="https://user-images.githubusercontent.com/899110/148948593-13d0ed59-998a-4453-9eab-f300eb003860.png">

Every Rule can have multiple Conditions. It can be configured if just one or all conditions need to match. Conditions match on Labels. They can check if a tag is equal or end/start with a string. The Value also can check if it is equal, not equal or contains the given string. 

<img width="794" alt="grafik" src="https://user-images.githubusercontent.com/899110/148950173-4a64f7b6-309f-4328-91c6-48ca5ce188a0.png">

As Outcome can be chosen to ignore or move the Host to a Folder. 
Remember that just the Fist found Outcome is used, the function to add multiple of them is for future features.


## Label Rules
Label Rules control, which of the found attributes are written as Labels to Checkmk. Also, there are options to rewrite them if needed.



<img width="700" alt="grafik" src="https://user-images.githubusercontent.com/899110/148950585-22b58f8a-337f-42ab-a280-fafda2707587.png">

Multiple Conditions can be added so that it is not needed to add always the same Rule, but just for another Tag. The Condition directly matches to the Tag Name. 

<img width="511" alt="grafik" src="https://user-images.githubusercontent.com/899110/148951065-3ecbdab4-3cfe-422b-9106-5ecf74fff5f3.png">

Multiple Outcomes can be picked. For Example, to Add or Dismiss the Tag. This way, it's possible to build a Whitelist. Or It's possible to Convert the Label Value. So, you change it to lower case, strip white spaces or replace White spaces with underscore. 