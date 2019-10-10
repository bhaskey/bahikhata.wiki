# Core
## Task Api
### POST
create a task, this is called when user posts a task
```json
POST
{
    "title" : "I want to get my apartment painted.",
    "details" : "I have a 3BHK apartment in Prestige Wellington Apartment at Jalahalli. I want it to painted with bright colors.",
    "location" : {
        "longitude" : "10.23476",
        "latitude" : "12.98561"
    },
    "taskType" : 1,
    "budgetType" : 1,
    "totalBudget" : 100
}
```
_Task type: 1 In-person, 2 Remote_

_budgetType: 1 hourly, 2 total_