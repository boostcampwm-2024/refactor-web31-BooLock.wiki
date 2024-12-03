- db에 저장되는 형태

```jsx
{
	"workspace_id": string,
	"workspace_state": {
        blocky에서 제공하는 save메서드를 통해 생성되는 데이터를 그대로 저장
	},
	"css_list": [
		{
			"class_name": string (css클래스 이름),
			"option_list":[
				{
					"property" : string,
					"value" : string,
					"is_checked": boolean,
				}
			]
		},
	],
	"is_css_reset" : boolean,
	"name": string,
	"thumbnail": string,
	"updated_at": string(date),
	"image_list": Map<string,string>,
	"image_map": Map<string,string>,
}
```

- api: get hoom List

request body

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