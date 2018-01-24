# Adding Validation To Custom Components
## Import the mixin

```js
<script>
  import validationMixIn from '../../mixins/validation'
  export default {
     name: 'b-',
     // Optional parameter is pipe separated list of DOM Events to validate on.  
     // Defaults to 'blur|input' 
     mixins: [validationMixIn()],
```
## Bind the validation attributes to the element.

```html
  <input v-bind="validationAttributes" />
```

## Adding Validation Rules

1.  Create a validation object.  This example shows creating a computed validation function that returns the validation object.

Check [here](http://vee-validate.logaretm.com/rules.html#syntax) for validation options.
```js
  computed: {
    validations () {
      let vals = {}
      if (this.max)
        vals.max_value = this.max
      if (this.maxlength)
        vals.max = this.maxlength
      if (this.min)
        vals.min_value = this.min
      if (this.minlength)
        vals.min = this.minlength
      if (this.pattern)
        vals.regex = this.pattern
      if (this.required)
        vals.required = true
      return vals
    }
```

2.  Add the directive to your component

```html
<input v-bind="validationAttributes" v-validate="validations" />
````

You can optionally trigger initial value validation.  This will force the validation on the initial field values.

```html
<input v-bind="validationAttributes" v-validate.initial="validations" />
```

Note: If you already have a properties object you want to bind, you can combine the two like this.

```html
<input v-bind="Object.assign(attributes,validationAttributes) v-validate.initial="validations" />
```

## Display errors
The mixin includes a variable named `invalid` and a list of errors in a variable named `errors`.

Here is one example of displaying the errors on the DOM.
```html
  <div v-if="invalid" :id="`error-${id}`" class="error">
    <span v-for="(error,index) in errors.all()" :key='index'>
      {{ error }}
    </span>
  </div> 
```