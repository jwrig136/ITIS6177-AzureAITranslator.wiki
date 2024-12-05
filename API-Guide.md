# Requests
API URL: http://68.183.139.171:3000

Swagger UI: http://68.183.139.171:3000/docs

**Note**: Example requests and responses are best suited for Postman

## Authentication
No authentication is needed.

## Language
### **URL**: `/languages`
- **Description**: Returns the set of languages currently supported by the translation methods.
- **Method**: `GET`
- **Parameters**: None

**Example Response:**
```json { 
{
  "translation": {
    "en": {
      "name": "English",
      "nativeName": "English",
      "dir": "ltr"
    },
    "es": {
      "name": "Spanish",
      "nativeName": "Español",
      "dir": "ltr"
    } 
}
```

- **Properties**:

```name```: Display name of the language in the locale requested via Accept-Language header.

```nativeName```: Display name of the language in the locale native for this language.

```dir```: Directionality, which is rtl for right-to-left languages or ltr for left-to-right languages.

[View all languages supported](https://github.com/jwrig136/ITIS6177-AzureAITranslator/wiki/Languages-Supported)


## Text Translation
### **URL**: `/detect`
- **Description**: Returns the source language code and a boolean variable denoting whether the detected language is supported for text translation and transliteration.
- **Method**: `POST`
- **Parameters**:

| Parameter | Type | Description |Required? |
|---------------|--------|------------------------------------------------------------------------------------------------------------------|----------|
| `text` | string | Specifies the language of the input text. Find which languages are available to translate from by looking up supported languages using the translation scope. If the `from` parameter is not specified, automatic language detection is applied to determine the source language. | Yes |


**Example Request:**
 
- **Body** (raw JSON):
```json
{
"text":"Hola mi amor"
}

```

**Example Response:**
```json
[
    {
        "isTranslationSupported": true,
        "isTransliterationSupported": false,
        "language": "es",
        "score": 1
    }
]
```

- **Properties**:

```language```: Code of the detected language.

```score```: A float value indicating the confidence in the result. The score is between zero and one and a low score indicates a low confidence.

```isTranslationSupported```: A boolean value that is true if the detected language is one of the languages supported for text translation.

```isTransliterationSupported```: A boolean value that is true if the detected language is one of the languages supported for transliteration.


### **URL**: `/translate`
- **Description**: Translate specified source language text into the target language text.
- **Method**: `POST`
- **Parameters**:

| Parameter | Type | Description |Required? |
|---------------|--------|------------------------------------------------------------------------------------------------------------------|----------|
| `text` | string | Specifies the language of the input text. Find which languages are available to translate from by looking up supported languages using the translation scope. If the `from` parameter is not specified, automatic language detection is applied to determine the source language. | Yes |
| `toLanguage` | string | Specifies the language of the output text. The target language must be one of the supported languages included in the translation scope. For example, use `to=de` to translate to German. It is possible to translate to multiple languages simultaneously by repeating the parameter in the query string. For example, use `to=de&to=it` to translate to German and Italian. | Yes |
| `fromLanguage`| string | Specifies the language of the input text. Find which languages are available to translate from by looking up supported languages using the translation scope. If the `from` parameter is not specified, automatic language detection is applied to determine the source language. | No |

**Example Request:**
- **Params:**

| Key           | Value  | Language           |
|---------------|--------|--------------------|
| `toLanguage`  | `en,sv`| English & Swedish  |

 
- **Body** (raw JSON):
```json
{
"text":"Hola mi amor"
}
```

**Example Response:**
```json
[
    {
        "detectedLanguage": {
            "language": "es",
            "score": 1
        },
        "translations": [
            {
                "text": "Hello, my love",
                "to": "en"
            },
            {
                "text": "Hej älskling",
                "to": "sv"
            }
       ]
    }
]
```

- **Properties**:

```detectedLanguage```: An object describing the detected language through the following properties:

```language```: A string representing the code of the detected language.

```score```: A float value indicating the confidence in the result. The score is between zero and one and a low score indicates a low confidence.

The ```detectedLanguage``` property is only present in the result object when language autodetection is requested.

```translations```: An array of translation results. The size of the array matches the number of target languages specified through the to query parameter. Each element in the array includes:

- ```to```: A string representing the language code of the target language.

- ```text```: A string giving the translated text.

## Dictionary
### **URL**: `/dictionary/lookup`
- **Method**: `POST`
- **Description**: Returns equivalent words for the source term in the target language.
- **Parameters**:

| Parameter | Type | Description |Required? |
|---------------|--------|------------------------------------------------------------------------------------------------------------------|----------|
| `text` | string | Specifies the language of the input text. Find which languages are available to translate from by looking up supported languages using the translation scope. If the `from` parameter is not specified, automatic language detection is applied to determine the source language. | Yes |
| `toLanguage` | string | Specifies the language of the output text. The target language must be one of the supported languages included in the translation scope. For example, use `to=de` to translate to German. It is possible to translate to multiple languages simultaneously by repeating the parameter in the query string. For example, use `to=de&to=it` to translate to German and Italian. | Yes |
| `fromLanguage`| string | Specifies the language of the input text. Find which languages are available to translate from by looking up supported languages using the translation scope. If the `from` parameter is not specified, automatic language detection is applied to determine the source language. | Yes |

**Example Request:**
- **Params:**

| Key           | Value  | Language           |
|---------------|--------|--------------------|
| `fromLanguage` | `es`| Spanish  |
| `toLanguage`  | `en`| English   |

 
- **Body** (raw JSON):
```json
{
"text":"Hola"
}

```

**Example Response:**
```json
[
    {
        "normalizedSource": "hola",
        "displaySource": "hola",
        "translations": [
            {
                "normalizedTarget": "hi",
                "displayTarget": "hi",
                "posTag": "OTHER",
                "confidence": 0.662,
                "prefixWord": "",
                "backTranslations": [
                    {
                        "normalizedText": "hola",
                        "displayText": "hola",
                        "numExamples": 1,
                        "frequencyCount": 9685
                    }
                ]
            },
            {
                "normalizedTarget": "hey",
                "displayTarget": "hey",
                "posTag": "OTHER",
                "confidence": 0.3179,
                "prefixWord": "",
                "backTranslations": [
                    {
                        "normalizedText": "oye",
                        "displayText": "oye",
                        "numExamples": 1,
                        "frequencyCount": 26810
                    },
                    {
                        "normalizedText": "hola",
                        "displayText": "hola",
                        "numExamples": 1,
                        "frequencyCount": 4650
                    },
                    {
                        "normalizedText": "mira",
                        "displayText": "mira",
                        "numExamples": 1,
                        "frequencyCount": 972
                    }
                ]
            },
            {
                "normalizedTarget": "yo",
                "displayTarget": "yo",
                "posTag": "OTHER",
                "confidence": 0.0104,
                "prefixWord": "",
                "backTranslations": [
                    {
                        "normalizedText": "oye",
                        "displayText": "oye",
                        "numExamples": 1,
                        "frequencyCount": 891
                    },
                    {
                        "normalizedText": "hola",
                        "displayText": "hola",
                        "numExamples": 1,
                        "frequencyCount": 152
                    },
                    {
                        "normalizedText": "che",
                        "displayText": "che",
                        "numExamples": 1,
                        "frequencyCount": 21
                    }
                ]
            },
            {
                "normalizedTarget": "howdy",
                "displayTarget": "howdy",
                "posTag": "OTHER",
                "confidence": 0.0097,
                "prefixWord": "",
                "backTranslations": [
                    {
                        "normalizedText": "hola",
                        "displayText": "hola",
                        "numExamples": 0,
                        "frequencyCount": 142
                    }
                ]
            }
        ]
    }
]
```

- **Properties**:

```normalizedSource```: A string giving the normalized form of the source term. For example, if the request is JOHN, the normalized form is john. The content of this field becomes the input to.

```displaySource```: A string giving the source term in a form best suited for end-user display. For example, if the input is JOHN, the display form reflects the usual spelling of the name: John.

```translations```: A list of translations for the source term. Each element of the list is an object with the following properties:

```normalizedTarget```: A string giving the normalized form of this term in the target language. This value should be used as input to.

```displayTarget```: A string giving the term in the target language and in a form best suited for end-user display. Generally, this property only differs from the normalizedTarget in terms of capitalization. For example, a proper noun like Juan has normalizedTarget = "juan" and displayTarget = "Juan".

```posTag```: A string associating this term with a part-of-speech tag.

## Error Handling

| Status Code | Description |
|----------|----|
| 200 | Success |
| 400 | One of the query parameters is missing or not valid. Correct request parameters before retrying. |
| 500 | An unexpected error occurred. If the error persists, report it with: date and time of the failure, request identifier from response header X-RequestId, and client identifier from request header X-ClientTraceId. |