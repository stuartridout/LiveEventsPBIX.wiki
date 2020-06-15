| [Home](https://github.com/stuartridout/LiveEventsPBIX/wiki) | [Deployment Guide](https://github.com/stuartridout/LiveEventsPBIX/wiki/Deployment-Guide) |
|---|---|

**Pre-requisites**

You need Power BI Desktop which is available from https://powerbi.microsoft.com/en-us/desktop/ 

## Step 1 - Obtain the dashboard files

Download the whole solution from [GitHub](https://github.com/stuartridout/LiveEventsPBIX/archive/master.zip)

## Step 2 - Obtain the data from Teams live event

You need to download two CSV files from the live event.  Details about how to do this are at https://support.office.com/en-us/article/Manage-a-live-event-recording-and-reports-in-Teams-6d1f5da9-74b7-4771-977d-b89eba194578

* Attendee engagement report (AttendeeReport.csv)
* Q&A report (Qna_Report.csv)

## Step 3 - Add the data into the live events log master file 

**There is an update to the specification of the Events table in the Excel log so you should check the sample log file to see an example of the changes required.**

In the file downloaded as part of Step 1 is an Excel file (Live Event Logs.xls) that will be the source of the Power BI report.  This is where you will add your attendee and Q&A data.

1. Open the file in Excel
1. Browse to the **Events** tab
1. Add your event in the table by assigning it a number, title and include the date, start time and end time.  You can replace the "First Event" when you are first setting up your events.
1. Browse to the **Attendees** tab
1. Open your AttendeeReport.csv that you downloaded from Microsoft Teams
1. Copy the data (excluding headers) and paste into the next available row on the **Attendees** tab in the master log file. Be sure not to overwrite data if maintaining multiple events in a series. 
1. You will be left with a blank column at the end, Event ID. Add the event ID from the correct event in the **Events** tab that you added earlier.  Fill this down so all entries have the correct ID.
1. Do the same with the Qna_Report.csv file by copying the data and pasting into the **QandA** tab, adding the Event ID into the final column in the same way as you did for Attendees.

## Step 4 - Update the Power BI Dashboard with the new data

1. Open the Live Events Analytics.pbix file in Power BI Desktop.  
This will load the dashboard with the demo data that it was populated with.
1. In the Home tab, click the dropdown next to **Transform data** and then **Data source settings**

![Toolbar navigation showing Transform data option expanded](./images/datasource.png)

3. Click the **Change Source...** button at the bottom of the pop-up.

![Data source settings panel](./images/sourcespanel.png)

4. Find your **Live Events Logs.xlsx** that you downloaded from your Live Event and click OK.
5. Depending on the data it might take a couple of minutes to apply the settings and update the queries.  There will be a white box that is shown in the middle of the screen that indicates progress.

## Subsequent updates to the data

If you want to add further event data you only need to repeat Step 3.  If you move the **Live Events Logs.xlsx** file then you will need to repeat Step 4 to re-point to the correct data file.

## Understanding the data

![Screenshot of Power BI report for live events](./images/liveeventoverview.png)

**Data categorisation**

For data analysis purposes views are categorised as follows.  As default the Zero length, Early View and Short View categories are excluded from the visualisations.

* Zero length - total view time is under 60 seconds
* Short view - total view time is under 5 minutes
* Long view - total view time is over double the event length.  This indicates that the viewer may have left the browser open.  This is set to be double the event length to account for people who may have "scrubbed back" when watching e.g. for accessibility they have replayed part of the session whilst in their original viewing.
* Low confidence - this is where the logs show that a participant has more join or reconnect activities than leave actions or vice-versa.  Total view time cannot be accurately determined so is set to be the length of the event.
* Early view - this is when a viewer has attempted to join the session and left before the event started.  View time is deemed to be zero length.

View types are either

* Live View - where view start time was during the original event broadcast
* Replay - where view start time was after the original broadcast finished

**Joining and leaving activity:** Joining times and leaving times are rounded down to five minute intervals in the graph for display purposes.   These include people who joined early before the event started or who have joined late to watch the replay of the event after it has finished.   This may cause the joining and leaving graph to be compressed (as seen here).  You may wish to exclude these using the filter in Power BI.

1. Expand the Filters pane on the right hand side, choose **RoundedTime**, change Filter type to Advanced filtering and use is before and is after to select your times.   
1. Click **Apply filter** at the bottom of the filter pane.

![Screenshot showing how to filter data in Power BI](./images/filteringdate.png)

**Question and Answer data:** The graph, number of questions and top question answers are filtered to top level questions only so if a question is asked, responded to, and then a follow-up question in the same thread, this is shown as one question.  If a question is asked, responded to and then the same person asks a new question then that will show as two questions.

Question times for the graph are rounded down to the nearest five minute interval for aggregation in the graph.  As above (for joining and leaving activity) if someone posts a question after the event has closed this may impact the scaling of the graph.  You can use the same filtering as above to exclude outlier questions that may impact the graph.  See Joining and leaving activity above.

The word cloud and content includes questions, responses and follow-up questions so you can click on a word cloud and it filters the content to include that word.

![Screenshot showing word cloud](./images/liveeventoverviewp2.png)

## Changelog

* 26/05/2020 - v6 - included support for local timezones so UTC timestamps (from live event logs) are now translated into local time zones at point of data refresh.
* 15/06/2020 - v7.1 - Major release that includes extended user insights including time tracking for events. 