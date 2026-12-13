# URP_4560_Final
Contains the link to CyBox complete .zip for my URP 4560: GIS Programming and Automation final project:

https://iastate.box.com/s/96y2i6y3nlixophhze3tn7niw8ptwt2q

Hello! Welcome to Megan Graves' final submission for URP 4560!

----
# general instructions
Final Project Script.py is the only script to run the project. Python 1.13.13

Inside the FinalProject folder is the ArcGIS .aprx file. ArcGIS Pro 3.7.1

To run the python toolbox, open FinalProject.aprx, navigate to the toolbox, and open the tool called 'Script,' because I did not end up changing it from the default name. : )
Insert the Road_Network shapefile into prompt 1, and the Iowa Crash Data layer file (.lyrx) into prompt 2.
If you want to you can change the output default name to like, the county you choose. Up to you.
Enter in your county as chosen- all caps, no caps, proper caps, should all work.
Select what severity you want to look at, or leave blank for all processing. 
And run! Whoo! Hopefully I remembered to put all the requirements in!


----
# ai
AI was used in the editing part of the project, to identify fixes to certain errors, and to help me understand exactly what some lines of code meant. Only small sections of my code were offered at one time, in different windows, to make sure that I would be doing the connections and knew nearly everything about what my code did and how. No AI was used in creating the project idea or in the final poster.

An example of an AI prompt and my modifications is as follows:
## Me: 
"how can i make this able to contain more than one value: severityList = ["Fatal", "Major Injury", "Minor Injury", "Possible/Unknown", "Property Damage Only"] severityNumList = dict(zip(severityList, range(1, 6))) severityNum = severityNumList[severity]"
## LLM (Gemini): 
" To look up multiple severities at once, change severity from a single string into a list of strings and use a list comprehension to map each item to its number.
python
severityList = [
    "Fatal",
    "Major Injury",
    "Minor Injury",
    "Possible/Unknown",
    "Property Damage Only",
]
severityNumList = dict(zip(severityList, range(1, 6)))

#Pass multiple values as a list
severities = ["Fatal", "Minor Injury"]

#Look up all matching numbers
severityNums = [severityNumList[s] for s in severities]
print(severityNums)  # Output: [1, 3]
Use code with caution.

Handling Unknown or Mixed Inputs

• Avoid crashes on missing values: Use .get(s) instead of [s] if an input string might not exist in severityNumList (returns None instead of raising a KeyError).
• Support single or multiple values: If severity might sometimes be a single string and sometimes a list, normalize it first:
python
if isinstance(severity, str):
  severity = [severity]

severityNums = [severityNumList.get(s) for s in severity]
Use code with caution.
If you share more details, I can tailor this to your workflow:
• Input format (a comma-separated string, user input, or a pandas DataFrame column)
• How unknown values should be handled (ignored, flagged, or assigned a default number) 
"

## My modification: 
I looked at the recommended code, compared it to my own, and tried to figure out what was different, and why the LLM's would work. If i decided to use it, I would copy the lines that would result in the correct process happening, then modify the variable names that it inevitably got wrong.


----
Thanks! 
