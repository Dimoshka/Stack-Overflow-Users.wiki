# StackOverflow User List:

GET 
https://api.stackexchange.com/2.2/users?page=1&pagesize=30&site=stackoverflow

```
Display Data | JSON Key
User Name    | display_name
User Avatar  | profile_image
Reputation   | reputation
Location     | location
User Age     | age
```

GET
[https://api.stackexchange.com/2.2/users/{userId}/reputation-history?page=1&pagesize=30&site=stackoverflow](https://api.stackexchange.com/2.2/users/139985/reputation-history?page=1&pagesize=30&site=stackoverflow)

```
Display Data    | JSON Key
Reputation Type | reputation_history_type
Change          | reputation_change
Created At      | creation_date
Post ID         | post_id
```
