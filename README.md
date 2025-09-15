STUDY TRACKER APPLICATION

Author       : Sakshi Pankaj Borhade  
Date Created : 28/07/2025  
Language     : Java  
File Output  : Study.csv (for exported logs)  

===================================================================
DESCRIPTION
===================================================================

Study Tracker is a Java-based console application designed to help students keep a log of their daily study activities. The system allows users to:
- Record study logs with subject, duration, and description.
- Display all recorded logs.
- Summarize logs based on date or subject.
- Export logs into a CSV file for future use or sharing.

===================================================================
FEATURES
===================================================================

1. **Insert New Log**
   - Records today's date automatically.
   - Prompts for subject name, duration (in hours), and a brief description.

2. **Display All Logs**
   - Lists all study entries in the format:
     ```
     YYYY-MM-DD | Subject | Duration | Description
     ```

3. **Summary by Date**
   - Aggregates and displays total study hours per day.

4. **Summary by Subject**
   - Aggregates and displays total study hours per subject.

5. **Export to CSV**
   - Exports all records to a file named `Study.csv` in the following format:
     ```
     Date,Subject,Duration,Description
     ```

6. **Exit**
   - Cleanly terminates the application.

===================================================================
REQUIREMENTS
===================================================================

- Java Development Kit (JDK) 8 or above.
- A terminal or IDE that supports console input/output.

===================================================================
HOW TO RUN
===================================================================

1. Open terminal/command prompt.
2. Navigate to the directory containing `StudyTrack.java`.
3. Compile the code using:
