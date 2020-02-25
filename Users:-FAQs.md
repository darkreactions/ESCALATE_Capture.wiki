# Capture
# General FAQs
1.  I received a python error and I don't know what it is
    1. **Solution 1:** Download a [fresh template](https://github.com/darkreactions/ESCALATE_Capture) from the capture repo and re-enter the run information
    2. **Solution 1:** Redownload the code base from the master branch
    3. 
# Report
## General FAQs
1.** I received the following error: "The service is currently unavailable"**
   1. **Solution:** Wait a couple seconds and then run again
2. **An error message appeared during "Building Folders" section of the report generation**
   1. Check the log file <yourfoldername_LogFile.log> and locate the offending run
   2. Navigate to the offending folder in the targeted data repository (e.g. 4-Data-Iodides)
   3. Inspect the files in the run (especially preparation interface or expdataentry google sheets)
   4. Rerun report after making any necessary fixes to the run (often missing information, quotes in the notes section, unresolved unicode characters, etc)
   5. Repeat as needed or contact ipendleton .at. haverford.edu for additional assistance
3. **I received an error message (long string of code)**
   1. Check the log file associated with your run.  Identify what folder was last targeted
   2. Visually inspect the folder.  Make sure that there are no duplicate file names with different file types
   3. Inspect the contents of each file.  Make sure there are no strange symbols or blank entries.
4. **I am concerned about the sampling of a particular run, what do I do?**
   1. Try repeating the generation of the run by executing python runme.py <myfile> again
   2. Try changing the order of the reagents in the Experiment 1 Reagents
   3. Manually specify the wells to ensure that the desired spread of volumes is obtained
## FAQs for Windows Users
1. I am using windows and.... <insert question>
   1. **Solution:** Probably get a [better operating system](https://ubuntu.com/), install a [virtual machine](https://www.virtualbox.org/manual/ch01.html), or learn about [WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10).
1. ESCALATE report hangs when executing the `python runme.py <foldername>` command
   1. **Solution:** Likely caused by powershell shifting to insert mode.  [Disable this option](https://serverfault.com/questions/204150/sometimes-powershell-stops-sending-output-until-i-press-enter-why)