# Capture
# General FAQs
1. **I received a python error and I don't know what it is**
   1. Download a [fresh template from the ESCALATE_capture](https://github.com/darkreactions/ESCALATE_Capture)  and re-enter the run information
   2. Redownload the code base from the master branch
   3. Finally, reach out to a developer for help!
2. **I am concerned about the sampling of a particular run, what do I do?**
   1. Try repeating the generation of the run by executing `python runme.py <myfile>`
   2. Try changing the order of the reagents in the Experiment 1 Reagents
   3. Manually specify the wells to ensure that the desired spread of volumes is obtained
# Report
## General FAQs
1. **I received the following error: "The service is currently unavailable"**
   1. **Solution:** Wait a couple seconds and then run the script again (up-key followed by enter in most terminals)
2. **An error message appeared during "(2/6) Starting Download and Directory Parsing..." OR "(3/6) Dataset download complete. Unpacking JSON Files..." section of the report generation**
   1. Check the log file <yourfoldername_LogFile.log> and locate the offending run
   2. Navigate to the offending folder in the targeted data repository (e.g. 4-Data-Iodides)
   3. Inspect the files in the run (especially preparation interface or expdataentry google sheets)
   4. Rerun report after making any necessary fixes to the run (often missing information, quotes in the notes section, unresolved unicode characters, etc)
   4. Remove the local directory and attempt rerunning from the beginning
   5. Repeat as needed or contact ipendleton .at. haverford.edu for additional assistance
3. **I received an error message (long string of code)**
   1. Check the log file associated with your run.  Identify what folder was last targeted
   2. Visually inspect the folder.  Make sure that there are no duplicate file names with different file types
   3. Inspect the contents of each file.  Make sure there are no strange symbols or blank entries.
4. **I am not seeing the expected headers in the final dataframe**
   1. Ensure that the correct strings are present to translate in dataset_rename.json
   2. Check that the expworkup/type_command.csv table has the desired shortnames
   3. Chemaxon is terribly inconsistent with names and deliveries. Some functions export multiple headers.  The default set has been vetted.  Ensure that additional functions are delivering the expected results!  You can see more information in the CXCALC_LOG.txt files (./<myrun folder>/logging/CXCALC_LOG.txt).  Compare expected in the type_command.csv file with the generated features.
1. I received a 'Observation interface were not successfully validated. Please check log.' message.
   1. This error is simply a notification that some data did not meet the expected standard.  The exact infractions can be be found in the logfile of the run (<myrun folder>/logging/REPORT_LOG.txt) by searching for "tests.validation.validation".  The error message is a [python cerberus](https://docs.python-cerberus.org/en/stable/index.html#) schema validation.  
   2. This cannot be disabled (except by commenting out validation code), but adding the correct validation to ./tests/validation/schemas.py can resolve the issue. Please contact a developer if you would like to know more.
## FAQs for Windows Users
1. I am using windows and.... <insert question>
   1. **Solution:** Try a  [different operating system](https://ubuntu.com/), install a [virtual machine](https://www.virtualbox.org/manual/ch01.html), or learn about [WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10).
1. ESCALATE report hangs when executing the `python runme.py <foldername>` command
   1. **Solution:** Likely caused by powershell shifting to insert mode.  [Disable this option](https://serverfault.com/questions/204150/sometimes-powershell-stops-sending-output-until-i-press-enter-why)