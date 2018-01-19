# Adding Validation To Custom Components
## Import the mixin

```js
export default {
  import validationMixIn from '../../mixins/validation'

  name: 'b-',
  // Optional parameter is pipe separated list of DOM Events to validate on.  
  // Defaults to 'blur|input' 
  mixins: [validationMixIn()],
```