## Request
```json
data: {
    url: "websiteUrl",
    concepts: [{"filterName" : penalizeValue}]
}
```

## Response 
```json
{
	success: true,
	conceptMatch: {
		1: "concept"
	},
	wordMatch: {
		word: "sentenceContext",
		...
	}
}
```