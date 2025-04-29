# Review
A framework for validation in CRUD forms has been made to be expanded in the future.

## How validation is defined
`<CrudForm>`'s property `dataFields` now takes a [`jsonschema`](https://json-schema.org) object defining the data type, input type, required status, and more for each field. This is used both for defining input layout and validation. The standard cigar schema is found in `cigar-fields.json`

`cigar-fields.json`:
```json
{
    "$schema": "http://json-schema.org/draft-07/schema#",
    "type": "object",
    "properties": {
      "Cigar Brand": {
        "type": "string",
        "inputType": "basic",
        "autosuggest": true,
        "missingMessage": "All cigars must have a brand"
      },
      "Cigar Name": {
        "type": "string",
        "inputType": "basic",
        "autosuggest": false,
        "missingMessage": "All cigars must have a name"
      },
      ...
      "Strength_Profile": {
        "type": "string",
        "inputType": "mapped range",
        "enum": ["", "Mild", "Mild-Medium", "Medium", "Medium-Full", "Full"],
        "zero": true
      },
      ...
      "Sizes": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "Size": {
              "type": "string",
              "inputType": "basic",
              "autosuggest": true
            },
            ...
            "In_Stock": {
              "type": "boolean",
              "inputType": "checkbox"
            },
            "Price": {
              "type": "string",
              "inputType": "price",
              "pattern": "^[0-9]+(\\.[0-9]{2})?$"
            }
          },
          "required": ["Size"]
        }
      }
    },
    "required": ["Cigar Brand", "Cigar Name"]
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
        const required = props.dataFields.required;
        if (field) {
            if (required.includes(key)) {
                if (!value || value.length === 0 || value === "null" || value === "") {
                    return field.missingMessage ?? "This field is required";
                } else return false;
            }
        } else {
            console.log("no field")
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