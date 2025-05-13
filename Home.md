# FollowUpReminder
Auto tag calender to follow up interview 

Step by step setting auto tag calender, you can adjust it to your needs !

Step 1 : Setting your spreadsheet
- Create table on spreadsheet with format as follows
  
![image](https://github.com/user-attachments/assets/623b4c33-5c64-41b6-887f-8d64db0b3146)
  
- Open Extensions -> App Script -> Add a File
- Copy FollowUpReminder.gs
- On line var `calendarId = sheet.getRange("I3").getValue(); change "I3"` with your cell which store your Calendar ID.

Step 2 : Setting the Calender
- open google calendar in your browser
- Add Custom calendar 
![image](https://github.com/user-attachments/assets/a9da8174-d05f-42f2-9516-4d6073569df6)
- Scroll down until you find Calendar ID (this is ID the used on step 1)

Step 3 : Setting trigger for automate script and tag your calendar
- On App Script, find trigger menu 
- Create new trigger 
- Choose function and select "FollowUpReminder"
- Scroll down and change event source, choose "Time Driven" 
- Select type of time based trigger (set when this script runs)
- As for me, I set it every day. And I choose 09:00 AM - 10:00 AM

If everything is done, don't forget to check your script. Is it integrated with your calendar or not. If so, it will look like this. 
![image](https://github.com/user-attachments/assets/50d94638-044f-4992-9645-524ed183426a)

Note : by trigger options, you will receive notifications every day if on that day there is a schedule for follow up.

The date with a grey background indicates that the follow-up schedule has been missed.
