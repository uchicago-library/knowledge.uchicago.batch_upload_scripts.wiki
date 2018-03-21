This workflow depends on the proquest export zip files in /projects/etd being in owncloud and indexed.

1. Create a CSV file containing the following columns   
  - Graduation
  - Division
  - Department
  - Student Last Name
  - Student First Name
  - Student Middle Name
  - Title	
  - IR participation	
  - Delayed release (to IR)	
  - Delayed release (to ProQuest)	
  - Publishing option
1. Use the find_dissertations CLI script pointed at the dissertations index file and the location of the ProQuest files and the CSV file that you created to locate the Proquest objects for the dissertations that you want to add to knowledge.uchicago.edu
1. Use the matches.txt file created by the find_dissertations CLI script with the  saf_generation CLI script to generate a SimpleArchiveFormat pointed at the etd_extraction and etd_crosswalk configuration files to generate a SimpleArchiveFormat directory
1. zip the generated SimpleArchiveFormat directory provided validation of everything passed correctly
1. Login into knowledge.uchicago.edu and choose the batch upload (.zip) option. Upload the SimpleArchiveFormat.zip file that you just created and confirm that you want upload. 
1. Provided that everything went okay with the upload and record creation process, you should see a success dialog now.