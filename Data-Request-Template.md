# Request for data collection review form 
1. What questions will you answer with this data?
	* Answers

2. Why does Mozilla need to answer these questions? Are there benefits for users? Do we need this information to address product or business requirements? Some example responses:
	* It will provide information essential for understanding importance of the various items, what's important to users, and prioritize future work based on it

3. What alternative methods did you consider to answer these questions? Why were they not sufficient?
	* No other way to collect this data

4. Can current instrumentation answer these questions?
	* No, we didn't have events for these items 

5. List all proposed measurements and indicate the category of data collection for each measurement, using the Firefox data collection categories found on the Mozilla wiki.

Measurement Description | Data Collection Category | Tracking Bug # |
| --- | ----- | ----- |
Description | Category | PR link

6. How long will this data be collected? Choose one of the following:
	* I want this data to be collected for 6 months initially (potentially renewable).

7. What populations will you measure?
All countries and channels that have data collection on.

8. If this data collection is default on, what is the opt-out mechanism for users?
	* Toggle switch for 'Send Usage Data' in the app settings.

9. Please provide a general description of how you will analyze this data.
	* By monitoring the count of how often users are performing these actions.

10. Where do you intend to share the results of your analysis?
	* With the mobile team.

11. Is there a third-party tool (i.e. not Telemetry) that you are proposing to use for this data collection? If so:
	* No.
	
Documentation has been updated in this PR and will be reflected in our [metrics.md](https://github.com/mozilla-mobile/firefox-ios/blob/main/Docs/metrics.md) file