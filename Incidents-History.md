# Incidents History
Note: All Date and Times used are in UTC+8.<br>
Important: Only known or logged incidents are being shown here.<br>

## Be The First!
Be the one to first know about incidents about cronjobs at https://z9g5tjtn.status.cron-job.org/ and Github Actions on https://www.githubstatus.com/.<br><br>

### July 9, 2023 - 8:18PM
Status: ✓Resolved<br>
Issue: The syncing has been stopped and it was down for almost half an hour.<br>
Cause: The Personal Access Tokens were accidentally commited in the repository as part of the Code Transparency.<br>
Solution: Github automatically revoked the PATs and I just generated a new one for each of the hosting providers.<br>
Note: Nothing was compromised.

### July 9, 2023 - 8:00PM
Status: ✓Resolved<br>
Issue: For 3 minutes the syncing stopped.<br>
Cause: Undetermined (Possibly Server Crashes)<br>
Solution: Backup Solutions works as expected<br>
Note: Mitigated by Backup Solutions

### July 9, 2023 - Approximately 5:00PM
Status: ✓Resolved<br>
Issue: The Backup Solution is not working at all since it was created. It returns HTTP 401 on InfinityFree's native cronjob.<br>
Cause: Improper Configuration of the PHP Script<br>
Solution: Configuration was fixed.<br>
Note: Not discovered until 9:20PM.


### July 9, 2023 - 1:45PM and 4:30PM
Status: ✓Resolved<br>
Issue: Backup Solution is down for almost 25 minutes or more.<br>
Cause: Undetermined (Possibly Website Sleep Time)<br>
Solution: No need<br>
Note: No Effect. Backup no.2 (000WebHost)

### July 9, 2023 - 8:45AM
Status: ✓Resolved<br>
Issue: Main Solution is down for 3 to 6 minutes.<br>
Cause: Undetermined (Possible Server Overload)<br>
Solution: Mitigated by Backup Solutions<br>
Note: X10 Hosting (x14 server). Logged by cron-job.org.

### July 8, 2023 - Unknown Time(s)
Status: ✓Resolved<br>
Issue: Main Solution is down for no more than 10 minutes for 3 to 5 times. This causes some minimal effect of syncing delays.<br>
Solution: Nothing (Since there's no mitigation plans available yet at this time)<br>
Note: Logged by Cron-job.org but time is unknown. Main Solution (X10 Hosting - x14 server)

