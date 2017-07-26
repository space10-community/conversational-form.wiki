Add implementation specific options to how the User Interface reacts. All are optional.

Default values are defined in this [interface](https://github.com/space10-community/conversational-form/blob/develop/src/scripts/cf/interfaces/IUserInterfaceOptions.ts). Which is also a good place to get a feeling of parameters.

```javascript
conversationalForm = window.cf.ConversationalForm.startTheConversation({
	userInterfaceOptions:{
		controlElementsInAnimationDelay: 250,
		robot: {
			robotResponseTime: 0,
			chainedResponseTime: 400
		},
		user:{
			showThinking: true,
			showThumb: true
		}
	}
});


````

#### Outline of the parameters:

`controlElementsInAnimationDelay`

number (milliseconds), controls the timeout of how long it shall take for control elements (radio/check/option buttons) to appear after robot question.


***


#### robot interface
```javascript
robot:{
	// show thinking dots for robot, defaults to 0
	robotResponseTime: 0,
	// the delay in-between chained robot responses, in milliseconds
	chainedResponseTime: 250
},
````


***



#### user interface
```javascript
user:{
	// to show thinking state or not, defaults to false;
	showThinking: false,
	
	// to show user thumbnail, defaults to false
	showThumb: false
}
````


***



#### text input, TBD
```javascript
input:{

}
````