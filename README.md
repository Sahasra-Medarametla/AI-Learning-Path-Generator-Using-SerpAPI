**AI Learning Path Generator using n8n**

**Introduction**

This project builds an AI Learning Path Generator using n8n.
The system takes a learning goal from the user, researches relevant resources, and automatically creates a structured learning plan with scheduled study sessions.

The learning plan is saved in Google Docs, and each study session is added to Google Calendar.

**What the System Does**

-The automation performs the following tasks:

-Takes a learning goal as input

-Creates a day-wise learning plan

-Searches the internet for learning resources

-Generates a Google Doc with the full learning path

-Schedules study sessions in Google Calendar

**Tools Used**

n8n – Workflow automation platform

Google Gemini AI – Generates the learning plan

SerpAPI – Finds learning resources online

Google Docs – Stores the learning plan

Google Calendar – Schedules learning sessions

**Workflow Steps**

-Chat Trigger
The user enters a learning goal (example: 5-day React learning plan).

-AI Agent Processing
Gemini AI analyzes the goal and creates a structured learning plan.

-Research Resources
SerpAPI searches the internet for tutorials, articles, and videos.

-Create Google Document
A new Google Doc is created to store the learning plan.

-Update Document Content
The AI adds topics, learning points, and resource links.

-Schedule Calendar Events
Study sessions are added to Google Calendar automatically.

**Workflow Architecture**

Chat Trigger

↓

AI Agent (Gemini AI)

↓

Research Resources (SerpAPI)

↓

Create Google Doc

↓

Update Learning Plan

↓

Schedule Events in Google Calendar

**Example Input**
Create a 5-day learning plan for React
Output

-A Google Document containing the learning plan

-Calendar events scheduled for each learning session

-Curated learning resources and tutorials

**Benefits**

-Automated learning plan creation

-Organized study schedule

-Recommended learning resources

-Saves time in planning courses

**Future Improvements**

-Add personalized difficulty levels

-Support multiple learning goals

-Integrate progress tracking

-Send daily learning reminders
