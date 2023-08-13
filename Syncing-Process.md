# Syncing Process
## Check the Recent Workflow Runs
[![Routine Sync of EasyList Mirror](https://github.com/thedoggybrad/easylist-mirror/actions/workflows/updater.yml/badge.svg?branch=main)](https://github.com/thedoggybrad/easylist-mirror/actions/workflows/updater.yml)

## Syncing Schedule Methods
To prevent this unofficial mirror's possible unreliability, I set up some solutions for it to become more reliable. All commits related to the unofficial filters must only be committed by @syncbot-easylistmirror only.<br>
1.) PHP script on X10 hosting via cron-job.org (Main)<br>
A scheduled cron job on cron-job.org that runs every 3 minutes and it runs a PHP script hosted on X10 hosting (x14 server). The said script will trigger the Github Action workflow via the Personal Access Token.<br><br>
2.) PHP script on X10 hosting via cron-job.org (Backup)<br>
A scheduled cron job on cron-job.org that runs every 10 minutes and it runs a PHP script hosted on X10 Hosting (x11 server). The said script will check if there is no commit on this repository in the last 10 minutes or so. If there's no commit for that timeframe it probably means that the main solution is down and it will trigger the Github Action workflow via the Personal Access Token.<br><br>
3.) PHP script on 000WebHost hosting via cron-job.org (Backup)<br>
A scheduled cron job on cron-job.org that runs every 10 minutes and it runs a PHP script hosted on 000WebHost. The said script will check if there is no commit on this repository in the last 10 minutes or so. If there's no commit for that timeframe it probably means that the main solution is down and it will trigger the Github Action workflow via the Personal Access Token.<br><br>
4.) PHP script on X10 hosting via Native Cronjob (Backup)<br>
A scheduled cron job on X10 Hosting's native cronjobs that runs every 60 minutes and it runs a PHP script hosted on X10 Hosting (x11 server). The said script will check if there is no commit on this repository in the last 60 minutes or so. If there's no commit for that timeframe it probably means that cron-job.org is down and it will trigger the Github Action workflow via the Personal Access Token.<br><br>
5.) PHP script on 000WebHost hosting via Native Cronjob (Backup)<br>
A scheduled cron job on 000WebHost's native cronjob that runs every 60 minutes and it runs a PHP script hosted on 000WebHost. The said script will check if there is no commit on this repository in the last 60 minutes or so. If there's no commit for that timeframe it probably means that cron-job.org is down and it will trigger the Github Action workflow via the Personal Access Token.<br><br>
~~6.) PHP script on InfinityFree via Native Cronjob (Backup)<br>
A scheduled cron job on InfinityFree's native cronjobs that runs every 15 minutes and it runs a PHP script hosted on InfinityFree. The said script will check if there is no commit on this repository in the last 15 minutes or so. If there's no commit for that timeframe it probably means that cron-job.org is down and it will trigger the Github Action workflow via the Personal Access Token.~~<br>
Important: This method is currently unavailable due to InfinityFree's discontinuation of its native cron jobs. We will find a new method to replace this.

## Further Resources (For Uptime Monitoring)
•Github Status: https://www.githubstatus.com/ <br>
•The cron job monitor: https://z9g5tjtn.status.cron-job.org/