- db에 저장되는 형태

```jsx
{
	"room_id": string,
	"worksapce_state": {
		"toolbox": string([{"id":int, "xml":string}]),
		"canvas": string(xml),
	},
	"cssList":[
		{
			"id": id,
			"name": string (css클래스 이름),
			"options":[
				{
					"type":"font-size",
					"value":12,
					"avable":true,
				}
			]
		},
	],
	"thumnail": string,
	"updated_at": string(date),
}
```

- api: get hoom List

request body: 

```jsx
{
	"id_list": ["~~~", "~~~",],
}
```

response body

```jsx
[
	{
		"room_id": string,
		"name": string,
		"updated_at": string,
	},
]
```