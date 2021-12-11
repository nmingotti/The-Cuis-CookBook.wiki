# Date
One can obtain the current date, represented as an instance of [Date][Date Docu], like this:

```Smalltalk
Date today.   "=> 15 August 2021 "
```

# Time
The time of the day, as an instance of [Time][Time Docu], can be obtained like this::

```Smalltalk
Time now.      "=> 3:15:04.483133 pm "
```

# Both Date and Time in one go
A timestamp including the time and the date, an instance of [DateAndTime][DateAndTime Docu], can obtained
like this

```Smalltalk
DateAndTime now.    "=> 2021-08-15T15:15:26.957885+00:00 "
```

[Date Docu]: https://cuis-smalltalk.github.io/#/Kernel-Chronology?id=date
[Time Docu]: https://cuis-smalltalk.github.io/#/Kernel-Chronology?id=time
[DateAndTime Docu]: https://cuis-smalltalk.github.io/#/Kernel-Chronology?id=dateandtime