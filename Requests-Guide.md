# Requests
API URL: http://68.183.139.171:3000

Swagger UI: http://68.183.139.171:3000/docs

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

View all languages supported

## Text Translation
- **URL**: `/detect`
- **Method**: `POST`
- **Description**: Returns the source language code and a boolean variable denoting whether the
detected language is supported for text translation and transliteration.
- **Parameters**:

| Parameter | Type | Description |Required |
|---------------|--------|------------------------------------------------------------------------------------------------------------------|----------|
| `toLanguage` | string | Specifies the language of the output text. The target language must be one of the
supported languages included in the translation scope. For example, use `to=de` to translate to German.
It&#39;s possible to translate to multiple languages simultaneously by repeating the parameter in the query
string. For example, use `to=de&amp;to=it` to translate to German and Italian. | Yes |
| `fromLanguage`| string | Specifies the language of the input text. Find which languages are available to
translate from by looking up supported languages using the translation scope. If the `from` parameter isn&#39;t
specified, automatic language detection is applied to determine the source language. | No |

- **Example Request** (Postman)
- **Method**: POST
- **URL**: `https://api.example.com/detect`
- **Headers**:
- `accept: application/json`
- **Body** (raw JSON):
```json
{
"term":"book"
}

```
- **Example Response**
json { &quot;language&quot;: &quot;en&quot;, &quot;isTranslationSupported&quot;: true }
### 3. Translate Text
- **URL**: `/translate`
- **Method**: `POST`
- **Description**: Translate specified source language text into the target language text.
- **Parameters**:

| Parameter | Type | Description | Required |
|---------------|--------|------------------------------------------------------------------------------------------------------------------|----------|
| `text` | string | The text to be translated. | Yes | `toLanguage` | string | Specifies the language of the output text. The target language must be one of the supported languages included in the translation scope. For example, use `to=de` to translate to German. It&#39;s possible to translate to multiple languages simultaneously by repeating the parameter in the query string. For example, use `to=de&amp;to=it` to translate to German and Italian. | Yes |
| `fromLanguage`| string | Specifies the language of the input text. Find which languages are available to translate from by looking up supported languages using the translation scope. If the `from` parameter isn&#39;t specified, automatic language detection is applied to determine the source language. | No |
| `toLanguage`| string | Specifies the language of the input text. Find which languages are available to translate from by looking up supported languages using the translation scope. If the `from` parameter isn&#39;t specified, automatic language detection is applied to determine the source language. | Yes |

- **Example Request** (Postman)
- **Method**: POST
- **URL**: `https://api.example.com/translate`
- **Headers**:
- `accept: application/json`
- **Body** (raw JSON):
```json
{
&quot;text&quot;: &quot;Hello&quot;,
&quot;toLanguage&quot;: &quot;de&quot;

}
```
- **Example Response**
json { &quot;translatedText&quot;: &quot;Hallo&quot; }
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