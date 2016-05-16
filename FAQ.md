## Q: How does the automated server status work?
A: I have a worker job that pings the Kronos game servers every 20 seconds. For every ping made, a report is stored on the response (up or down), which is then retrieved by the front-end via an API. 

## Q: Isn't that DDoSing?!
A: No, this is a very low overhead to TwinStar's servers.

## Q: Won't the IPs change when TwinStar move servers?
A: These new IPs have been added.

## Q: Why is the timer set to Tuesday 17th May at 2PM CEST?
A: The TwinStar staff have completed the migration and have announced (here)[http://www.kronos-wow.com/2016/05/16/maintenance/] that the servers will be up between 10AM and 2PM CEST. This is a worst-case scenario.

## Q: Are you accepting contributions?
A: Sure are! Feel free to fork and issue PRs for both the API and front end repositories.