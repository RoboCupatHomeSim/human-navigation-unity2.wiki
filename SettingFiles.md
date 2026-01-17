A list of the settings file is as follows:
1. SIGVerseConfig / HumanNavi / HumanNaviConfig.json
1. SIGVerseConfig / HumanNavi / HumanNaviScore.json

For configuration files of SIGVerse please refer to the following website.  
https://github.com/RoboCupatHomeSim/common-unity2/wiki/SettingFiles

# HumanNaviConfig.json
<table>
<tr><th> No </th><th> Name </th><th> Type </th><th> Example </th><th> Description </th></tr>
<tr>
  <td> 1 </td><td> teamName </td><td> string </td><td> Hum@n Navigation </td>
  <td> Team Name </td>
</tr>
<tr>
  <td> 2 </td><td> sessionTimeLimit</td><td> int </td><td> 300 </td>
  <td> Time limit of each session [second] </td>
</tr>
<tr>
  <td> 3 </td><td> maxNumberOfTrials </td><td> int </td><td> 12 </td>
  <td> Max number of the trials </td>
</tr>
<tr>
  <td> 4 </td><td> recoverUsingScoreFile </td><td> bool </td><td> false </td>
  <td> Read HumanNaviScore.txt or not. <br>
  It is for recovery in case of some failure. <br>
  <strong>true:</strong> Start from the continuation of the score file. <br>
  <strong>false:</strong> Normal mode. </td>
</tr>
<tr>
  <td> 5 </td><td> playbackType </td><td> int </td><td> 1 </td>
  <td> Playback mode <br>
  <strong>0:</strong> Do nothing <br>
  <strong>1:</strong> Record motions. <br>
  <strong>2:</strong> Play the recorded motions. </td>
</tr>
<tr>
  <td> 6 </td><td> taskInfoList </td><td> TaskInfo[] </td><td>  </td>
  <td>The environment, target object, and the destination to place the target object.</td>
</tr>
</table>

# HumanNaviScore.txt

HumanNaviScore.txt is a file recording the score output by the Human Navigation program.  
This file records the score for the first task on the first line and the score for the second task on the second line.

An example of the HumanNaviScore.txt is as follows.

```
70
100
60
20
```

The HumanNaviScore.txt file is fundamentally output to record the score, but a file already including scores can be used to start the next competitive task if recoverUsingScoreFile is **true** in HumanNaviConfig.json.
