**Stats DTS**

I was sick of getting notifications with ? for all the encounter stats. I use PGScout and when that was playing up, posts would come through with no encounter stats, and would look like this:

```
(Camberley) Lapras ♀
IV: ?% CP: ?
? / ?
Att: ? Def: ? Sta: ?
Available until 16:32:31 (21m 30s)
```

I created a new dts called <cpiv> that lists all the stats in one string, to replicate the three lines above in the middle.

If you want to use it, just add <cpiv> to your alarm. It is in this format:

`IV: <iv> CP: <cp> \n <quick_move> / <charge_move> + \n Att: <atk> Def: <def> Sta: <sta> \n`

My alarm.json looks like this:

```
"pokemon":{
	"username":"ScanBot",
	"webhook_url":"https://discordapp.com/api/webhooks/xxxxxxx",
	"title":"(<geofence>) <pkmn> <form> <gender>",
	"body":"<cpiv>Available until <24h_time> (<time_left>)",
	"url":"<gmaps>",
	"map": { 
		"enabled":"True",
		"width":"300",
		"height":"200",
		"maptype":"roadmap",
		"zoom": "15"
		}
```

**Monocle Egg Fix**

Standard PA checks for the in the webhook for the eggs for the time the raid begins. In Monkeys fork of Monocle that I use (https://github.com/MonkeyTedBaker/Monocle), the raid_begin field indicates when the egg spawned. The field needed for the actual raid begin time is raid_battle. This fork has been changed to reflect that.

**Gym names & team names**

The egg and raid notifications can have the gym name or the team name by adding these dts:

```
<gym_name>
<team>
```

Ensure that your scanner is sending the data in these field names also.

**Unown Form**

The Unown from is working here as long as your scanner sends the data to the webhook in this field:

`form`

**Logging messages removed**

I have 30 odd managers in my instance. I don't care about getting a log each time a pokemon or raid is outside a geofence. I only care when it is. The logging for fork reflects that.

