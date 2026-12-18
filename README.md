# Splunk use cases

Searches, dashboards and alerts for auditing and monitoring a Splunk environment: who uses which dashboards, how scheduled searches behave, and who logs in for the first time.

## Contents

| Folder | What it covers |
|---|---|
| [Dashboard metrics](Dashboard%20metrics/) | Which dashboards are viewed and updated, by whom and in which app. Includes the event types, field extraction and reports to set up. |
| [Scheduled saved searches](Scheduled%20saved%20searches/) | Which scheduled searches run most often, run longest or get skipped. Includes lookups, alerts and a Simple XML dashboard. |
| [alerts](alerts/) | Alerts for users logging in for the first time (for example to invite them to Splunk4Rookies) and for changes to ITSI services and KPIs. |

## How to use

Each folder has its own README with the searches and the knowledge objects to create first, such as event types, lookups and field extractions.

- Most searches read the `_internal` index, so you need a role that can search it.
- Some searches use a `splunkref` lookup that maps the hostnames of your Splunk servers to their role, for example `SearchHead Cluster1`. See [Scheduled saved searches](Scheduled%20saved%20searches/) for the format.
- Create lookups before the searches that write to them, so they are not owned by `nobody` and shared globally.

## Requirements

- Splunk Enterprise or Splunk Cloud Platform, with access to the `_internal` index
- Splunk IT Service Intelligence (ITSI) for the ITSI alert
