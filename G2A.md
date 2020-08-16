# Introduction

The G2A Module is a convenient location to find all Ground-to-Air commands that are used in the OGC. It is located in `/despatchers/scripts/G2A.py`. 

# Commands

Each command is written as a function and called by the despatcher node when a that command is received on the aircraft. There is a list of `recognised_commands` which will be used to reject all commands that are not recognised. 

The text commands and their functions are as follows:

<table>
    <thead>
        <tr>
            <th>Command</th>
            <th>Argument</th>
            <th>Function</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=3>ping</td>
            <td>nil</td>
            <td>
            
With no entry specified, ping will send the [regular payload](Regular-Payload-Design).

</td>
        </tr>
        <tr>
            <td>vibe</td>
            <td>The aircraft will return the vibe information. </td>
        </tr>
        <tr>
            <td>clipping</td>
            <td>The aircraft will return the clipping information. </td>
        </tr>
        <tr>
            <td rowspan=4>sms</td>
            <td>true</td>
            <td>Regular payloads will be sent to the GCS at regular intervals. </td>
        </tr>
        <tr>
            <td>false</td>
            <td>Regular payloads will not be sent</td>
        </tr>
        <tr>
            <td>short</td>
            <td>
            
The interval for regular payloads will be changed to `self._interval_1`. 
            
</td>
        </tr>
        <tr>
            <td>long</td>
            <td>
            
The interval for regular payloads will be changed to `self._interval_2`. 

</td>
        </tr>
        <tr>
            <td rowspan=2>statustext</td>
            <td>true</td>
            <td>The aircraft will send statustexts when they happen. </td>
        </tr>
        <tr>
            <td>false</td>
            <td>The aircraft will stop sending statustexts. </td>
        </tr>
        <tr>
            <td>arm</td>
            <td>nil</td>
            <td>The aircraft will be armed. </td>
        </tr>
        <tr>
            <td>disarm</td>
            <td>nil</td>
            <td>The aircraft will be disarmed. </td>
        </tr>
        <tr>
            <td>mode</td>
            <td>

See the string column of [this table](Regular-Payload-Design#Annex-A)
            
</td>
            <td>The aircraft will be set to the mode specified. </td>
        </tr>
        <tr>
            <td rowspan=2>wp</td>
            <td>set &lt;number&gt; </td>
            <td>This sets the current waypoint to &lt;number&gt; </td>
        </tr>
        <tr>
            <td>load &lt;wpfilename.txt&gt;</td>
            <td>
            
This finds &lt;wpfilename.txt&gt; and loads it into ArduPilot. 

</td>
        </tr>
        <tr>
            <td rowspan=4>mission</td>
            <td>load &lt;missionfilename.txt&gt;</td>
            <td>
            
This finds &lt;missionfilename.txt&gt; and loads it into the despatcher. Mission files contain names of different waypointfiles to be executed consecutively in a single mission. 

</td>
        </tr>
        <tr>
            <td>next</td>
            <td>Goes to the next waypoint file in the mission and loads it into ArduPilot. </td>
        </tr>
        <tr>
            <td>write</td>
            <td>Beta function</td>
        </tr>
        <tr>
            <td>update</td>
            <td>
            
This is a internal command used for [syncing of the waypoints folder](Mission-Sync). 

</td>
        </tr>
    </tbody>
</table>

# RQT

Placeholder