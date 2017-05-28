## ORM
Assume everything is string (nullable)

Show 1<->many Schedule
Show 1<->many Tickets

```
  {
    "image": "",
    "show": "1984",
    "theater": "Hudson\n141 W. 44th St\nbetween 6th and Broadway",
    "start_date": "5/18/2017",
    "close_date": "10/8/2017",
    "schedule": [
      {
        "Monday":null,
        "Tuesday":"8:00PM",
        "Wednesday":["2:00PM","8:00PM"],
        "Thursday":"8:00PM",
        "Friday":"8:00PM",
        "Saturday":["2:00PM","8:00PM"],
        "Sunday":"3:00PM",
        "start_date":null,
        "end_date":"6/26/2017"
      },
      {
        "Monday":"7:00PM",
        "Tuesday":"7:00PM",
        "Wednesday":"7:00PM",
        "Thursday":"7:00PM",
        "Friday":["5:00PM","9:00PM"],
        "Saturday":["5:00PM","9:00PM"],
        "Sunday":null,
        "start_date":"6/27/2017",
        "end_date":null
      }
    ],
    "ticket": [
      {
        "name":"Mobile Lottery",
        "amount":"$19.84",
        "payment_method":"credit card only",
        "description":"Enter via TodayTix mobile app beginning at midnight on the day of the performance. Winners are notified via push notification and email 2-4 hours before curtain. 2 tickets per person."
      }
    ],
    "url":"http://www.revisedtruth.com/"
  }
```