We have a [librarycard-dev mailing list](https://lists.wikimedia.org/mailman/listinfo/librarycard-dev) set up through which developers can receive notifications about server errors and downtime.

We use [Uptime Robot](https://uptimerobot.com/) to monitor the production and staging websites, in addition to the proxy server. When either website is down, subscribers of the mailing list will receive an email. We track uptime by verifying a page load on the [Home](https://wikipedialibrary.wmflabs.org/), [Activity](https://wikipedialibrary.wmflabs.org/activity/), and [Browse](https://wikipedialibrary.wmflabs.org/partners/) pages. Failure to load any page will send an email notification; a confirmation that the page is loading again after downtime will also be sent.

The mailing list also receives notifications for any Django `ERROR`-level logs, and emails from [OCLC System Alerts](https://oclc.service-now.com/status).

Contact Sam Walton or Jason Sherman if you want to be added to the mailing list. List membership is currently restricted to Wikipedia Library staff for data and privacy protection.