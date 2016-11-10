The Script Probe allows Sensus to deliver custom surveys to the user in response to either a schedule or the data coming off other probes. For example, one could configure a survey to display at particular times or randomly within particular time blocks. One could also configure a survey to display when a datum from another probe meets particular criteria.

# Data and Anonymization
In addition to what is defined for [[Probes|Probe#data-and-anonymization]], Script Probes generate data with the following fields and anonymizers (scripts and surveys are synonymous):

* `ScriptId`:  Identifier for a script. This does not change across invocations of the script.
* `ScriptName`:  Descriptive name for a script.
* `GroupId`:  Identifier for a set of inputs within the script. This does not change across invocations of the script.
* `InputId`:  Identifier for an within the script. This does not change across invocations of the script.
* `RunId`:  Identifier for a particular invocation of a script. This changes for each new invocation of the script.
* `Response`:  User's response to an input within the script.
* `Triggering Datum ID`:  If the script is triggered by a Datum from another probe, this is the Id of that datum.
* `Latitude`:  Latitude of GPS reading taken when user submitted the response (if enabled).
* `Longitude`:  Longitude of GPS reading taken when user submitted the response (if enabled).
* `LocationTimestamp`:  Timestamp of GPS reading (if enabled).
* `RunTimestamp`:  Timestamp of when a script survey was made available to the user for completion.
* `CompletionRecords`:  A trace of activity for the input.
* `SubmissionTimestamp`:  Timestamp of when the user tapped the Submit button on the survey form.

Note:  The `Timestamp` field described for all [[Probes|Probe#data-and-anonymization]] indicates the time when the particular input (e.g., text box) was completed by the user. Compare this with `LocationTimestamp`, `RunTimestamp`, and `SubmissionTimestamp` above.

When a user submits a survey, a `ScriptDatum` object with the above fields is submitted for each input in the survey (e.g., each text entry, multiple-choice item, etc.). However, if the user does not submit the survey, no such `ScriptDatum` objects will be submitted. As a means of tracking the deployment and response/non-response of surveys, Sensus also submits an additional `ScriptRunDatum` object each time the survey is displayed to the user, regardless of whether the user ends up submitting their survey answers. These `ScriptRunDatum` objects have the following fields:

* `ScriptId`:  Identifier for a script. This does not change across invocations of the script.
* `ScriptName`:  Descriptive name for a script.
* `RunId`:  Identifier for a particular invocation of a script. This changes for each new invocation of the script.
* `ScheduledTimestamp`:  Some scripts are triggered by other probes, and some scripts are scheduled. If the script is of the latter type, this field indicates when the script was scheduled to run.
* `Triggering Datum ID`:  If the script is triggered by a Datum from another probe, this is the Id of that datum.
* `Latitude`:  Latitude of GPS reading taken when the survey was displayed to the user (if enabled).
* `Longitude`:  Longitude of GPS reading taken when the survey was displayed to the user (if enabled).
* `LocationTimestamp`:  Timestamp of GPS reading (if enabled).