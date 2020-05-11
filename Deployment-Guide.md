**Pre-requisites**

You need Power BI Desktop which is available from https://powerbi.microsoft.com/en-us/desktop/ 

## Step 1 - Obtain the data

You need to download two CSV files from the Live Event.  Details about how to do this are at https://support.office.com/en-us/article/Manage-a-live-event-recording-and-reports-in-Teams-6d1f5da9-74b7-4771-977d-b89eba194578

* Attendee engagement report (AttendeeReport.csv)
* Q&A report (Qna_Report.csv)

## Step 2 - Update the Power BI Dashboard with the new data

1. Open the Live Events Analytics.pbix file in Power BI Desktop.  
This will load the dashboard with the demo data that it was populated with.
1. In the Fields panel on the right hand side select the ellipsis … for Attendee Data and then Edit Query
1. In the Query Settings in the right hand pane select the cog icon next to Source at the top of the Applied Steps.
A pop up will be shown.
1. In the File path click Browse… and find your AttendeeReport.csv that you downloaded from your Live Event and click OK.
1. Click on Q&A Data in the Queries panel on the left hand panel
1. In the Query Settings in the right hand pane select the cog icon next to Source at the top of the Applied Steps.
A pop up will be shown.
1. In the File path click Browse… and find your Qna_Report.csv that you downloaded from your Live Event and click OK.
1. Click the Close & Apply button at the left of the toolbar.
1. Depending on the data it might take a couple of minutes to apply the settings and update the queries.  There will be a white box that is shown in the middle of the screen that indicates progress.

## Understanding the data
 
**Time adjustment:** It is important to note that times for leaving, joining and questions are in UTC so you may need to be aware that times may be displayed differently e.g. showing an hour earlier than actuals for BST.

**Joining and leaving activity:** Joining times and leaving times are rounded down to five minute intervals in the graph for display purposes.   These include people who joined early before the event started or who have joined late to watch the replay of the event after it has finished.   This may cause the joining and leaving graph to be compressed (as seen here).  You may wish to exclude these using the filter in Power BI.

1. Expand the Filters pane on the right hand side, choose RoundedTime, change Filter type to Advanced filtering and use is before and is after to select your times.  Remember that times are in UTC so you may need to adjust accordingly. 
1. Click Apply filter at the bottom of the filter pane.
 
**Question and Answer data:** The graph, number of questions and top question answers are filtered to top level questions only so if a question is asked, responded to, and then a follow-up question in the same thread, this is shown as one question.  If a question is asked, responded to and then the same person asks a new question then that will show as two questions.

Question times for the graph are rounded down to the nearest five minute interval for aggregation in the graph.  As above (for joining and leaving activity) if someone posts a question after the event has closed this may impact the scaling of the graph.  You can use the same filtering as above to exclude outlier questions that may impact the graph.  See Joining and leaving activity above.

The word cloud and content includes questions, responses and follow-up questions so you can click on a word cloud and it filters the content to include that word.