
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

### 2. Get problems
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
     { "text":  "pollution", 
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
                "country": "People's Republic of China",
                "link": "https://www.adb.org/documents/peoples-republic-china-country-partnership-strategy-2016-2032",
                "match": [
                    "pollution"
                ],
                "project_no": "cps-china-2016-2020 ",
                "score": 2.1886058,
                "section": " II. THE COUNTRY STRATEGY ",
                "source": " cps ",
                "subsection": " B. ADB Country Strategy | 1. Strategic Priorities | a. Managing Climate Change and the Environment (realizing and Ecological Civilization)23",
                "text": "adb will environmental sustainability and pollution control .",
                "title": "Country Partnership Strategy (2016-2020)",
                "type": "problem"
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
### 3. Get cause and effects
Endpoint: `/adb-api/get_problems`

Note: Show cause and effect given an input problem


**Request format:**

> {
>   "data": {
>      "text": **`<user input text>`**,
>      "type": **"cause_effect"**
>   }
> }

**Sample Request:**

```json
POST  /adb-api/get_problems

{ "data": 
     { "text":  "pollution", 
       "type": "cause_effect"
     }
}
```

**Sample Response:**

```json
{
    "data": {
        "data": [
            {
                "country": "People's Republic of China",
                "link": "https://www.adb.org/documents/peoples-republic-china-country-partnership-strategy-2016-2032",
                "match": [
                    "pollution"
                ],
                "project_no": "cps-china-2016-2020 ",
                "score": 2.1886058,
                "section": " II. THE COUNTRY STRATEGY ",
                "source": " cps ",
                "subsection": " B. ADB Country Strategy | 1. Strategic Priorities | a. Managing Climate Change and the Environment (realizing and Ecological Civilization)23",
                "text": "adb will environmental sustainability and pollution control .",
                "title": "Country Partnership Strategy (2016-2020)",
                "type": "cause"},

     ...
     ...


  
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
```

### 4. Generate texts from input keywords
Endpoint: `/adb-api/generate_text`

**Request format:**

> {
>   "data": {
>      "keywords": **`[keywords1, keywords2, keywords3]`**
>   }
> }


**Sample Request:**
```json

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
