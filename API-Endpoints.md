ADB Problem Tree Generator API Reference

Base URL: http://neuralmechanics.ai/adb-api


### 1. Get word suggestions
Endpoint: `/adb-api/suggest_words`

**Request format:**

> {
>   "data": {
>      "text": **`<user input text>`**
>   }
> }


**Sample Request:**
```json

POST  /adb-api/suggest_words

{
  "data": {
     "text": "po"
  }
}
```
**Sample Response:**
```json
{
    "data": [
        "poor",
        "policy",
        "poverty",
        "policies",
        "pollution",
        "potential",
        "population",
        "policy statement",
        "safeguard policy",
        "poverty reduction"
    ],
    "success": true
}
```

### 2-A. Get problems
Endpoint: `/adb-api/get_problems`

Note: Get results after User clicked `Search`

**Request format:**

> {
>   "data": {
>      "text": **`<user input text>`**,
>      "type": **"problem"**
>   }
> }

**Sample Request:**

```json
POST  /adb-api/get_problems

{ "data": 
     { "text":  "beijing air pollution", 
       "type": "problem"
     }
}
```
**Sample Response:**
```json
{
    "data": {
        "data": [
            {
                "country": "People’s Republic of China",
                "link": "https://www.adb.org/projects/documents/jilin-urban-development-project-rrp",
                "match": [],
                "project_no": "46048-002",
                "score": 0.7368137,
                "section": "Footnote",
                "source": " rrp ",
                "subsection": "",
                "text": "mega cities",
                "title": "Jilin Urban Development Project"
            },

            ....
            ....

        ],
        "related_keywords": [
            "air",
            "pollutants",
            "uses",
            "zones",
            "greenhouse",
            "emissions",
            "yangtze",
            "gas",
            "damage",
            "resource"
        ]
    },
    "success": true
}
}
```



### 2-B. Get causes
Endpoint: `/adb-api/get_problems`

Note: Get results after User clicked `Search`

**Request format:**

> {
>   "data": {
>      "text": **`<user input text>`**,
>      "type": **"cause"**
>   }
> }

**Sample Request:**

```json
POST  /adb-api/get_problems

{ "data": 
     { "text":  "beijing air pollution", 
       "type": "cause"
     }
}
```


### 2-C. Get effects
Endpoint: `/adb-api/get_problems`

**Request format:**

> {
>   "data": {
>      "text": **`<user input text>`**,
>      "type": **"effect"**
>   }
> }

**Sample Request:**

```json
POST  /adb-api/get_problems

{ "data": 
     { "text":  "beijing air pollution", 
       "type": "effect"
     }
}
```

### 3. Generate texts from input keywords
Endpoint: `/adb-api/generate_text`

**Request format:**

> {
>   "data": {
>      "keyword": **`[keywords1, keywords2, keywords3]`**
>   }
> }

**Sample Request:**
```
POST  /adb-api/generate_text

{
  "data": {
     "keyword": ["beijing air pollution", "rapidly growing emissions", "road transport for moving freight", "local air pollution", "global climate change"]
  }
}
```
**Sample Response:**
```json
{
    "data": [
        {
          "keyword": "beijing air pollution",
          "text": [ "text 1", "text 2", "text 3", ... , "textN"]
        },
        
        ...
        ...
    ],
    "success": true
}
```
