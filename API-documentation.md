# API documentation
The soundboard comes with an API backend for your automation pleasures.

## Sample info

To obtain an array with the info of all the available samples:

```
GET /api/samples
```

Example output:

```
[
	{
		url: "https://viller.men/soundboard/samples/loop/yoshi's%20island.ogg",
		name: "yoshi's island",
		id: "3153b81e",
		mtime: 1465334423,
		categories: [
			"loop"
		]
	},
	{
		url: "https://viller.men/soundboard/samples/loop/de%20huilende%20rappers/boutjes%20moertjes%20stekkertjes snoertjes.ogg",
		name: "boutjes moertjes stekkertjes snoertjes",
		id: "e6d4f390",
		mtime: 1465333910,
		categories: [
			"loop",
			"de huilende rappers"
		]
	}.
	{
		url: "https://viller.men/soundboard/samples/voice/wow effect.ogg",
		name: "wow effect",
		id: "68851e0f",
		mtime: 1465670673,
		categories: [
			"voice"
		]
	}
]
```

You can refine this list by adding a query to the request:

```
GET /api/samples?query=rappers|wow
```

Example output:

```
[
	{
		url: "https://viller.men/soundboard/samples/loop/de%20huilende%20rappers/boutjes%20moertjes%20stekkertjes%20snoertjes.ogg",
		name: "boutjes moertjes stekkertjes snoertjes",
		id: "e6d4f390",
		mtime: 1465333910,
		categories: [
			"loop",
			"de huilende rappers"
		]
	}.
	{
		url: "https://viller.men/soundboard/samples/voice/wow effect.ogg",
		name: "wow effect",
		id: "68851e0f",
		mtime: 1465670673,
		categories: [
			"voice"
		]
	}

]
```

Separating arguments with a space will perform an AND match, and separating them by a pipe will perform an OR match. This behavior mimics the actual soundboard client as closely as possible (it does not use the API for this, as API calls are expensive).