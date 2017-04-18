Metrics data (in json format - described in Data section below) can be either uploaded from a local machine, or if the data is already in S3, transferred to the database from S3. These scripts first require the config file be filled out with the correct S3 and API server credentials.
# Data Requirements
 The scripts require that the filenames of each file be in the format <mission>_<recorder>_<channel>_<start MET>. This format is necessary to obtain all the information needed in the database. For example, A11_HR1U_CH10_00000175000.json is a valid metrics json name.  

As far as the content of the json file, lists of start_time and end_time values are required. If these are not supplied, the scripts will catch this error and use to file to upload metrics. The start_time and end_time values in each position are in milliseconds, relative to the met_start time on the given file. The start_time and end_time in position 0 in the list correspond to the metrics in position 0 in the other lists. Example (say this file is A11_HR1U_CH10_00000175000.json):  
{   
  "start_time": ["0", "65.35", "130.619", "207.392", "284.933", "358.552"],  
  "end_time": ["65.35", "130.619", "207.392", "284.933", "358.552", "398.185"],  
  "word_count":  ["10", "1", "13", "9", "12", "1"],  
  "speakers": ["SPK2", "SPK1", "SPK1", "SPK3"]  
}  
  
To analyze this lets first take position 0 in all the lists. This means that from time (175000 + (0 * 1000))
to (175000 + (65.35 * 1000)), the word_count to be represented on the graphs is 10. This is an individual entry in the database.  
  
The entries for "speakers" and "interaction_matrix" do not behave this way, however. These values are all uploaded together as a list instead of individual entries into the database, using the met_start of the file as the start time and the maximum "end_time" value as the end time. These are used to populate the chord diagram for a given interval. 
