Setup conditional flows, show only a tag if certain conditionals from other tags are meet.

See example on branch conditional -> examples/development.html (examples refactor coming up!)

### Simplest way to setup a conditional

Setup some initial radio buttons
```html
<fieldset cf-questions="Ready to try a conditional flow?">
	<input type="radio" name="cfc-intro" id="intro-yes" value="yes">
	<label for="intro-yes">Yes</label>

	<input type="radio" name="cfc-intro" id="intro-no" value="no">
	<label for="intro-no">No thanks</label>
</fieldset>
```

Then add a new tag with `cf-conditional-` + attribute `name` -> ex.: `<input type="text" cf-conditional-[input-name]="...`
```html
<!--this input tag shows only if radio button with value yes was clicked-->
<input
	type="text"
	cf-questions="Question to ask.."
	cf-conditional-cfc-intro="yes" /> <!-- here we do the mapping -->
```



### Mutiple conditions
Add multiple conditions to a tag:
```html
<input
	type="text"
	cf-questions="Question to ask.."
	cf-conditional-cfc-hello="world" /> <!-- will check for name attribute cfc-hello -->
	cf-conditional-cfc-world="hello" /> <!-- will check for name attribute cfc-world -->
```

### Multiple values for condition
Add multiple values for a condition
```html
<input
	type="text"
	cf-questions="Question to ask.."
	cf-conditional-cfc-intro="yes||no" /> <!-- multiple values -->
```

### Regular expression
```html
<input
	type="text"
	cf-questions="Question to ask.."
	cf-conditional-cfc-intro="^yes$" /> <!-- regexp -->
```


Conditionals are tag level, so setting a conditional on ex. fieldset does nothing.