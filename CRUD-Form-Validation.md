# Review
A framework for validation in CRUD forms has been made to be expanded in the future.
Currently, only `required` metadata fields are validated.
The implementation has not been expanded to be usable for arrays.

## How validation is defined
`<CrudForm>`'s property `dataFields` has been expanded to include required status, data type, and more for each field.
Here, fields can be defined, and their responses as well.

`cigar-fields.json`:
```json
{
    "Cigar Brand": {
        "required": true,
        "type": "string",
        "message": "Cigar brand is required",
        "autosuggest": true
        
    },
    "Cigar Name": {
        "required": true,
        "type": "string",
        "message": "Cigar name is required",
        "autosuggest": false
    },
    "Wrapper": {
        "type": "string",
        "autosuggest": true
    },
    ...
}
``` 
`edit.js`:
```jsx
import cigarFields from `...`
// ...
<CrudForm
    // ...
    dataFields={cigarFields}
    // ...
></CrudForm
``` 
The method of validation for any definition is defined in the `ValidateField` method
**`ValidateField` returns either `false` or an error message**
```javascript
const validateField = (key, value, field) => {
    if (field)
    {
        if (field.type == "number") {
            if (!isNaN(parseInt(value))) {
                return "This field must be a number";
            } else return false;
        }
        if (field.required) {
            if (!value || value.length === 0 || value === "null" || value === "") {
                return "This field is required";
            } else return false;
        }
    }
    return false;
}
``` 

## How validation is handled
When input fields are changed, after the `localData` is changed, a handler event for validation is triggered
```html
<InputField
    ...
    onChange={(e) => {
        setLocalData({ ...localData, [key]: e.target.value });
        handleValidation(e, props.dataFields[key]);
    }}
    onRevert={(e) => {
        setLocalData({ ...localData, [key]: props.dataOriginal[key] });
        handleValidation(e, props.dataFields[key]);
    }}
    ...
></InputField>
``` 
```javascript
const handleValidation = (e, field) => {
    const { name, value } = e.target;
    const error = validateField(name, value, field);
    setErrors({ ...errors, [name]: error });
}
``` 
Although, this may be unnecessary. A `useEffect` method has been defined to ensure that anytime the `localData` array is changed, validation occurs.
```javascript
useEffect(() => {
    const tempErrors = {};
    if (props.dataFields && localData) {
        Object.entries(localData).forEach(([key, value]) => {
            const error = validateField(key, value, props.dataFields[key]);
            tempErrors = ({ ...tempErrors, [key]: error });
        })
    }
    setErrors(tempErrors);
}, [localData]);
```
As demonstrated in the previous two snippets, **the purpose of validation is to manage an `errors` array.**


## Error tracking and displaying
The main purpose of tracking errors is to prevent the CRUD form from being submitted when there exist invalid inputs. When there are `true` items in the `errors` array, the "Submit" button is disabled
```html
<button id="submit"
    onClick={(e) => {
        props.onSubmit(localData);
    }}
    disabled={Object.values(errors).some(error => error !== false)}
>Submit</button>
``` 
However, a secondary purpose is to highlight invalid entries in real-time. Two properties have been added to `<InputField>`:
```html
 <InputField
    ...
    setErrors={setErrors}
    error={errors[key]}
></InputField>
``` 
This allows the component to display current errors, as well as set errors to `false` upon revert.