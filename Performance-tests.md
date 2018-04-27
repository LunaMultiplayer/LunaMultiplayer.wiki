After doing a test run of 5 minutes and with 4 vessels I extracted this performance information from the Server.exe process:

![Imgur](https://i.imgur.com/l7GmlXy.png)

You can see how the memory is around 50Mb and the cpu usage is quite low.
Bear in mind that the **dictionary** mode was used. If you use the **database** mode the memory would be even lower.

The detail of the CPU usage is the following:

![Imgur](https://i.imgur.com/Vcmi70d.png)

The main CPU user is the lidgren library so not much can be done for this

[![Analytics](https://ga-beacon.appspot.com/UA-118326748-1/wiki/Performance-tests?pixel&useReferer)](https://github.com/igrigorik/ga-beacon)