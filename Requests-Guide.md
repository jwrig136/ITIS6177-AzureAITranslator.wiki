# Requests
API URL: http://68.183.139.171:3000

Swagger UI: http://68.183.139.171:3000/docs

**Note**: Example requests and responses are best suited for Postman

## Language
### **URL**: `/languages`
- **Description**: Returns available languages for the Translate operation of Text Translation.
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

### 3. Translate Text
- **URL**: `/translate`
- **Method**: `POST`
- **Description**: Translate specified source language text into the target language text.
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
| `fromLanguage`| 'en'   | English            |
| `toLanguage`  | 'es,sv`| Spanish & Swedish  |

 
- **Body** (raw JSON):
```json
{
"text":"how are you"
}

```

**Example Response:**
```json
{
"text":"how are you"
}

### 4. Dictionary Lookup
- **URL**: `/dictionary/lookup`
- **Method**: `POST`
- **Description**: Returns equivalent words for the source term in the target language.
- **Parameters**:

| Parameter | Type | Description |
Required |
|---------------|--------|-----------------------------------------------------------------------------------------------------
-------------|----------|
| `term` | string | The term to look up in the dictionary.
| Yes |
| `toLanguage` | string | Specifies the language of the output text. The target language must be one of the
supported languages included in the translation scope. For example, use `to=de` to translate to German.
It&#39;s possible to translate to multiple languages simultaneously by repeating the parameter in the query
string. For example, use `to=de&amp;to=it` to translate to German and Italian. | Yes |

- **Example Request** (Postman)
- **Method**: POST
- **URL**: `https://api.example.com/dictionary/lookup`
- **Headers**:
- `accept: application/json`
- **Body** (raw JSON):
```json
{
&quot;term&quot;: &quot;book&quot;,
&quot;toLanguage&quot;: &quot;de&quot;
}

```
- **Example Response**
json { &quot;equivalents&quot;: [ &quot;Buch&quot;, &quot;Heft&quot; ] }
## Authentication
No authentication is needed.

## Error Handling

| Status Code | Description |
|----------|----|
| 200 | Success |
| 400 | One of the query parameters is missing or not valid. Correct request parameters before retrying. |
| 500 | An unexpected error occurred. If the error persists, report it with: date and time of the failure, request identifier from response header X-RequestId, and client identifier from request header X-ClientTraceId. |