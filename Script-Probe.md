The Script Probe allows Sensus to deliver custom surveys to the user in response to either a schedule or the data coming off other probes. For example, one could configure a survey to display at particular times or randomly within particular time blocks. One could also configure a survey to display when a datum from another probe meets particular criteria.

# Configuration
* `Trigger Windows`:  Daily time windows during which the survey should be deployed to the user. For example, if you wanted two surveys, one randomly between 9am-10am (e.g., 9:32am) and one randomly between 1pm-2pm (e.g., 1:56pm), then you would enter the following into Random Windows: 9:00-10:00,13:00-14:00. Note that the survey will be deployed at a random time during each future window (e.g., 9:32am and 1:56pm on day 1, 9:57am and 1:28pm on day 2, etc.). Alternatively, you may specify an exact time as follows:  9:00-10:00,11:32,13:00-14:00. The survey thus configured will also fire exactly at 11:32am each day.

# Data and Anonymization
In addition to what is defined for [[Probes|Probe#data-and-anonymization]], Script Probes generate data with the following fields and anonymizers (scripts and surveys are synonymous):

* `ScriptId`:  Identifier for a script. This does not change across invocations of the script.
* `ScriptName`:  Descriptive name for a script.
* `GroupId`:  Identifier for a set of inputs within the script. This does not change across invocations of the script.
* `InputId`:  Identifier for an input within the script. This does not change across invocations of the script.
* `RunId`:  Identifier for a particular invocation of a script. This changes for each new invocation of the script.
* `Response`:  User's response to an input within the script.
* `TriggerDatumId`:  If the script is triggered by a Datum from another probe, this is the Id of that datum.
* `Latitude`:  Latitude of GPS reading taken when user submitted the response (if enabled).
* `Longitude`:  Longitude of GPS reading taken when user submitted the response (if enabled).
* `RunTimestamp`:  Timestamp of when a script survey was made available to the user for completion.
* `LocationTimestamp`:  Timestamp of GPS reading (if enabled).
* `CompletionRecords`:  A trace of activity for the input.
* `SubmissionTimestamp`:  Timestamp of when the user tapped the Submit button on the survey form.

Note:  The `ScriptDatum.Timestamp` field described for all [[Probes|Probe#data-and-anonymization]] indicates the time when the particular input (e.g., text box) was completed by the user. Compare this with `LocationTimestamp`, `RunTimestamp`, and `SubmissionTimestamp` above.

When a user submits a survey, a `ScriptDatum` object with the above fields is submitted for each input in the survey (e.g., each text entry, multiple-choice item, etc.). However, if the user does not submit the survey, no such `ScriptDatum` objects will be submitted. As a means of tracking the deployment and response/non-response of surveys, Sensus also submits an additional `ScriptRunDatum` object each time the survey is displayed to the user, regardless of whether the user ends up submitting their survey answers. These `ScriptRunDatum` objects have the following fields:

* `ScriptId`:  Identifier for a script. This does not change across invocations of the script.
* `ScriptName`:  Descriptive name for a script.
* `RunId`:  Identifier for a particular invocation of a script. This changes for each new invocation of the script.
* `ScheduledTimestamp`:  Some scripts are triggered by other probes, and some scripts are scheduled. If the script is of the latter type, this field indicates when the script was scheduled to run.
* `TriggerDatumId`:  If the script is triggered by a Datum from another probe, this is the Id of that datum.
* `Latitude`:  Latitude of GPS reading taken when the survey was displayed to the user (if enabled).
* `Longitude`:  Longitude of GPS reading taken when the survey was displayed to the user (if enabled).
* `LocationTimestamp`:  Timestamp of GPS reading (if enabled).

Note:  The `ScriptRunDatum.Timestamp` field described for all [[Probes|Probe#data-and-anonymization]] indicates the time when the script survey was made available to the user for completion. It will equal `ScriptDatum.RunTimestamp` for any `ScriptDatum` objects that end up being submitted by the user.