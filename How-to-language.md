## Add a language
1. Create a JSON file in folder [lang](https://github.com/EliasSchaut/Discord-Bot-Template/tree/main/lang) and name it `text_<lang>.json`
2. Copy json from another language file and translate it
3. Edit lang_paths in [config file](Config-File)

## Special symbols
If you want to insert something into a text that is not known until runtime, you can do this using special characters used in this project:
- Write `%<index>` in lang-element for the gap on the i-th positions
- Call the function [`get_text`](https://github.com/EliasSchaut/Discord-Bot-Template/tree/main/lang/lang_helper.js) with the needed inserts, but be careful, the order is important

### Example
Lang-File:
```json
"text": "Here is the number %1 and also the number %0"
```
Method-Call:
```js
await msg.client.lang.get_text(msg, text, 42, 420)
// returns "Here is the number 420 and also the number 42"
```