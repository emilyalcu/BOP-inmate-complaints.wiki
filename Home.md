Background 
In June 2024 the Federal Bureau of Prisons released data from their Administrative Remedy Program, which allows federal prison inmates to make formal complaints. The Data Liberation Project received a copy of all 1.7 million database records relating to the Administrative Remedy System (with sensitive information redacted) and released them to the public along with detailed data documentation notes. 

Each record has a case number, category of complaint, facility of occurrence, case status, status update date, status reasons, and more. The data is now available to the public, but in its current state, it is only accessible to those who have experience working with large sets of data. To read more about how the dataset was acquired, view the Data Liberation Project's documentation: https://docs.google.com/document/d/1vTuyUFNqS9tex4_s4PgmhF8RTvTb-uFMN5ElDjjVHTM/edit?tab=t.0#heading=h.iw2h1hjfzqu0

Methods
The ultimate goal of this project was to make the BOP Inmate Complaint data more accessible to the general public and to provide a basic analysis and a variety of visualizations to help users better understand the data. 

The values in the dataset were stored using codes. BOP provided code translations to the Data Liberation Project in a variety of formats. This project includes python script which enables users to select a state to generate a series of enriched and expanded datasets (one for all submissions, another for unique complaints), allowing the data to be understood without having to consult the code translation documentation. An R script also generates a series of analysis reports and visualizations, which will help the user to further understand the data. 

The user can also run the script on all records, allowing them to compare state averages and trends to national averages and trends.

Users can run a single Python script, which will run both the R script and the Python script for the selected state. Jupyter Notebooks are also provided, to allow users to better understand how the data is being manipulated and analyzed. 


Explanation of Outputs 
- Data:
    - [State]_Submissions: This is a simple subet of the original complaint-filings.csv dataset which only contains submissions that were made while in a facility located in the selected state.
    - [State]_SubmissionsEnriched: This dataset is an enriched version of the [State]_Submissions dataset with 7 additional columns:
        - subcount: the number of submissions associated with the Case Number
        - rejcount: the number of rejected submissions associated with the Case Number
        - cldclocount: the number of Closed Denied or Closed Other submissions associated with the Case Number 
        - clgacccount: the number of Closed Granted or Accepted submissions associated with the Case Number
        - earliest_sitdtrcv: the earliest Submission Date Received for the Case Number
        - latest_sdtstat: the most recent Date Latest Status Assigned for the Case Number 
        - days_between: a calculation of the number of days in between earliest_sitdtrcv and latest_sdtstat, which shows how much time had passed between the initial submission and the latest update.
    - [State]_SubmissionsEnrichedExpanded: This dataset is an expanded version of the [State]_SubmissionsEnriched dataset. All column headers and values have been translated to plain English, allowing users to browse the raw data more easily.
    - [State]_UniqueComplaintsEnriched: This dataset is a subset of the [State]_SubmissionsEnriched dataset. Each Case Number is represented only once. Only the submission with the most recent Submission Date Received value will be shown. This allows us to create visualizations and evaluate the most common types of complaints without having to deal with duplicate complaints.
    - [State]_UniqueComplaintsEnrichedExpanded: This dataset is an expanded version of the [State]_UniqueComplaintsEnriched dataset. All column headers and values have been translated to plain English, allowing users to browse the raw data more easily.

- Analysis:
    - [State]_GeneralReport.csv: The general report presents 10 key calculations, which can help us better understand the dataset. The calculations include:
        - Total number of submissions
        - Number of unique complaints (distinct Case Numbers)
        - Number of rejected submissions across all submissions
        - Average number of rejections per unique Case Number
        - Max number of rejected submissions for a unique complaint
        - Number of unique complaints Closed Granted or Accepted
        - Number of unique complaints Closed Denied or Closed Other
        - Number of unique complaints with all submissions rejected
        - Average number of rejections per unique complaint with all submissions rejected
        - Average number of days between first submission and last status update for unique complaint
    - [State]_NumberOfRejectionsCount.csv: A report which shows the breakdown of the number of rejected submissions for a single unique complaint. Submissions are rejected due to administrative errors, such as not including enough copies of the paperwork, not signing in the correct place, or sending the documents to the incorrect office. 
    - [State]_PrimarySubjectAnalysis.csv: A report which shows the status breakdown of the most common Primary Subjects for unique complaints. 
        - Closed Granted/Accepted: There is at least one submission that was granted or accepted for the Case Number. 
        - Closed Denied/Closed Other: There is at least one submission that was denied for the Case Number
        - Rejected Only: All submissions were rejected. None of them where given the status of Closed Granted, Accepted, Closed Denied, or Closed Other. This means the complaint was never formally inspected due to paperwork errors. 
    - [State]_PrimarySubjectByStatus.pdf: A visualization of the [State]_PrimarySubjectAnalysis.csv report.
    - [State]_PrimarySubjectsYearlyBreakdown.pdf: A visualization which shows the top 10 Primary Subjects for unique complaints between Jan 2000 - May 2024. For each of the top 10 complaints we can see how the number of complaints with that Primary Subject per year fluxuates through the years. 
    - [State]_SecondarySubjectAnalysis.csv: A report which shows the status breakdown of the most common Secondary Subjects for unique complaints. 
        - Closed Granted/Accepted: There is at least one submission that was granted or accepted for the Case Number. 
        - Closed Denied/Closed Other: There is at least one submission that was denied for the Case Number
        - Rejected Only: All submissions were rejected. None of them where given the status of Closed Granted, Accepted, Closed Denied, or Closed Other. This means the complaint was never formally inspected due to paperwork errors. 
    - [State]_SecondarySubjectByStatus.pdf: A visualization of the [State]_SecondarySubjectAnalysis.csv report, which only shows the top 25 Secondary Subjects. 
    - [State]_SecondarySubjectsYearlyBreakdown.pdf: A visualization which shows the top 10 Secondary Subjects for unique complaints between Jan 2000 - May 2024. For each of the top 10 complaints we can see how the number of complaints with that Secondary Subject per year fluxuates through the years. 
    - ALL_UniqueComplaintsPer10kInmates.pdf: A visualization which uses the national BOP population per year to show the number of unique complaints nationally per 10,000 inmates each year from 2000-2023.
    - ALL_PrimarySubjectsYearlyBreakdownPer10kInmates.pdf: A visualization which finds the top 10 Primary Subjects from 2000-2024 and shows a breakdown of the number of unique complaints made per 10,000 inmates (based on BOP pop data) each year.

