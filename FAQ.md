# FAQ

## Q: How does the automated server status work?
A: I have a worker job that pings the Kronos game servers every 20 seconds. For every ping made, a report is stored on the response (up or down), which is then retrieved by the front-end via an API. 

## Q: Isn't that DDoSing?!
A: No, this is a very low overhead to TwinStar's servers.

## Q: Won't the IPs change when TwinStar move servers?
A: Yes, the IPs will change. I have a mechanism in place for adding & removing tracked servers easily, meaning when the new IPs are determined, they will be added.

## Q: Why is the timer set to Tuesday 17th May at 8AM GMT+2?
A: This is 12 hours after the announcement by TwinStar. 

In their latest announcement timed 20.00 GMT+2, TwinStar have stated that all services are going down at 22.00 GMT + 2 on Monday the 16th for approximately 2 hours while they complete the migration. 12 hours from this announcement time is 8AM GMT+2.

The Kronos servers may be up before the 12 hours are up, and TwinStar may push this back further - nobody knows. This countdown is just there to give you an an approximate waiting time. It's the best we can do with current information.

## Q: Are you accepting contributions?
A: Sure are! Feel free to fork and issue PRs for both the API and front end repositories.