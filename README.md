# simple_uni_timetable
java console application that extracts essential information from official university class schedule to create a simpler class schedule that is easier to interpret than the official one.
The application uses string functions to extract the information based on patterns in the text.
the patterns that the application finds in the text is specifically tailored to the class schedule exported from ELTE neptun for a student at ELTE campus Szombathely. Other text patterns for other university schedules may will be added later as a further development.
Input: official class schedule in a text file in a tabular format, output: txt timetable in tabular format with the necessary fields - subject name, course type, time, location.
The delimiter of the fields in the tabular format is passed as commandline parameter, as well as the input text file and output text file.
The commandline parameters are processed in this order: input_file output_file delimiter_of_fields
The input and output file paths can be relative or absolute.
when no commandline arguments passed, the commandline output is:
Usage: java timetable.Timetable input_file output_file delimiter_of_fields
To run the program properly n linux if the delimiter is a special character e.g.  tab, use this:
java timetable.Timetable "testInput.txt" "testOutput.txt" "$(echo -en '\t')"
