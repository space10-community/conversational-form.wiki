The **Formless** feature allow you to setup a Conversational Fore without a form tag.

Example see [examples/formless.html](https://github.com/space10-community/conversational-form/blob/master/examples/formless.html) and [JSON](https://github.com/space10-community/conversational-form/blob/master/examples/files/formless.json)

JSON follows the rules of previous documentation, so you have

`options` this is the [initialise parameters](https://github.com/space10-community/conversational-form#full-list-of-initialise-parameters-es6typescript-syntax)

`tags` these are your form tags, simplest example:
```javascript
{
	"tag": "input",
	"type": "text"
}
```

A tag in JSON follows the supported native HTML tag standards, like min, max, pattern, value, type, so if you want to add min or max you just write it:
```javascript
{
	"tag": "input",
	"type": "text",
	"min": 3,
	"max": 10
}
```
Same goes for Conversational Attributes, here we set the label:
```javascript
{
	"tag": "input",
	"type": "text",
	"value": "prefilled value",
	"cf-label": "Please insert text"
}
```

After you have setup your JSON (or loaded..) then you call `var cf = window.cf.ConversationalForm.startTheConversation(json)` and the Conversation is started.

Formless uses DOM API under the hood to build logic, so you are able to do
```javascript
console.log(cf.formEl)
```
Which returns the form element generated from your JSON.

All other functionality of Conversational Form works with Formless.

Please see the above example of how to use Formless to communicate with a web-service and inject new tags at runtime.