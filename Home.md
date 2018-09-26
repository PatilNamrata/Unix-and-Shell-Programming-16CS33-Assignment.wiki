Welcome to the Unix-and-Shell-Programming-16CS33-Assignment wiki!

## Command:journalctl

Options:
## 1)-S Option:
 -S, --since=

 Description:Start showing 
 entries on or newer than the 
 specified date, or on or older 
 than the specified date, 
 respectively. Date 
 specifications should be of the 
 format "2012-10-30 18:17:16".If 
 the time part is omitted, 
 "00:00:00" is assumed. If only 
 the seconds component is 
 omitted, ":00" is assumed. If 
 the date component is omitted, 
 the current day is assumed. 
 Alternatively the strings  
 "yesterday", "today","tomorrow" 
 are understood, which refer to 
 00:00:00 of the day before the 
 current day, the current day, 
 or the day after the current 
 day, respectively.  "now" 
 refers to the current time. 
 Finally, relative times may be 
 specified, prefixed with "-" or 
 "+", referring to times before 
 or after the current time, 
 respectively. For complete time 
 and date specification, see 
 systemd.time(7). Note that -- 
 output=short-full prints 
 timestamps that follow 
 precisely this format.

Output:

![screenshot 23](https://user-images.githubusercontent.com/43228553/45949692-5e628e00-c01a-11e8-8f17-8bddbe90ad24.png)


## 2)-F Option:
 -F, --field=

 Description:Print all possible 
 data values the specified field 
 can take in all entries of the
 journal.

 Output:

![screenshot 17](https://user-images.githubusercontent.com/43228553/45949651-370bc100-c01a-11e8-8982-22e8b52eded4.png)


## 3)-N Option:

 -N, --fields

 Description:Print all field 
 names currently used in all 
 entries of the journal.

output:

![screenshot 25](https://user-images.githubusercontent.com/43228553/45949675-4be85480-c01a-11e8-9eb9-2cea8ced6957.png)



## 4)-p Option:

-p, --priority=

 Description:Filter output by
 message priorities or priority 
 ranges. Takes either a single 
 numeric or textual log level 
 (i.e. between 0/"emerg" and 
 7/"debug"), or a range of
 numeric/text log levels in the 
 form FROM..TO. The log levels 
 are the usual syslog log levels 
 as documented in syslog(3),i.e.  
 "emerg" (0), "alert" (1),"crit" 
 (2),"err" (3), "warning" (4), 
 "notice" (5), "info"(6),"debug" 
 (7). If a single log level is 
 specified, all messages with 
 this log level or a lower 
 (hence more important) log 
 level are shown. If a range is 
 specified, all messages within 
 the range are shown, including 
 both the start and the end 
 value of the range. This will 
 add "PRIORITY=" matches for the 
 specified priorities.

 Output:![screenshot 27](https://user-images.githubusercontent.com/43228553/46070703-11a6c080-c19c-11e8-9dd3-37d77096f9d4.png)



## 5)-c Option:

-c, --cursor=

 Description: Start showing 
 entries from the location in 
 the journal specified by the 
 passed cursor.

 Output:![screenshot 26](https://user-images.githubusercontent.com/43228553/46070691-09e71c00-c19c-11e8-84a0-031efe3a362f.png)















