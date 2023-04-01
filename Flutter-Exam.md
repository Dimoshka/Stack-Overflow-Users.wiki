OVERVIEW
You will create an application allow user to view list of StackOverflow (SOF) user, their reputation history and bookmark their favorite user.

GENERAL REQUIREMENT:
    • You can choose any architecture, state management to build your project
    • You can choose any third party to build your project.
    • Source code is required to be uploaded to personal GitHub account
    • Aiming for app performance, source code structure, memory, battery, network usage.
    • Test cases should be included at least for business logic layer
    • Feel free to create your own UX/UI.

1. StackOverflow User List:
    • List out all of SOF user list. User must be able to scroll down to see all of SOF user.
    • User can bookmark / de-bookmark a SOF user.
    • Provide option for user to see only SOF user that has been bookmarked.
    • When the app is restarted, all bookmark setting must be maintained.
    • Application is required to work smoothly while user scrolls down to more SOF user.

API Information:
 	 	 				
URL:
GET 
https://api.stackexchange.com/2.2/users?page=1&pagesize=30&site=stackoverflow


Header:
Key
Value
Accept
application/json;charset=utf-t
Accept-Language
en


Parameters:
Parameter
Value
Meaning
page
Start from 1 to n
Page index
pagesize
30
Items per page
							




Display Data:
Display Data
JSON Key

User Name
display_name
User Avatar
profile_image
Reputation
reputation
Location
location
User Age
age

			
2. SOF User Reputation

    • User can click on any SOF user to see their detail reputation.

URL:

GET https://api.stackexchange.com/2.2/users/{userId}/reputation-history?page=1&pagesize=30&site=stackoverflow


Header:
Key
Value
Accept
application/json;charset=utf-t
Accept-Language
en




Parameters:
Parameter
Value
Meaning
page
Start from 1 to n
Page index
pagesize
30
Items per page
userId
139985
User id 
							



Display Data:

Display Data
JSON Key
Reputation Type
reputation_history_type
Change
reputation_change
Created At
creation_date
Post ID
post_id


NOTES:
    • More info about these APIs can be found at https://api.stackexchange.com/docs
    • Display data is data need to display on UI for user, we can store more field on DB for coding purpose.