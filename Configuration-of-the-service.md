<p>The configuration of the ApsDefence service is done through the configuration file `ApsDefence.conf` - this JSON file contains the following values:</p>

<table>
<tr><th>Key</th><th>Data type</th><th>Default</th><th>Details</th></tr>
<tr><td><b>blockPeriod</b></td><td>Number</td><td>60</td><td>The length of time that the firewall rule will remain in the environment and also the period of time that the service looks for failed logons for a particular IP</td></tr>
<tr><td><b>maxFailedLoginAttempts</b></td><td>Number</td><td>3</td><td>The number of failed attempts within the `blockPeriod` that will trigger a firewall rule to be added</td></tr>
<tr><td><b>autoBlockUsernames</b></td><td>Arry of strings</td><td><i>empty</i></td><td>List of usernames to block - RegEx is supported</td></tr>
</table>

<p>Any changes to the config will require a service restart</p>