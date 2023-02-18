# Accessing and setting values
All input components have a .setValue and .getValue function:
```html
<st-input id="myInput" label="Input"></st-input>
```
```javascript
let v = "myValue";
//set value
document.querySelector("#myInput").setValue(v);
//read value
document.querySelector("#myInput").getValue();
```
Additionally you can also use the value attribute:
```html
<st-input value="myValue" id="myInput" label="Input" ></st-input>
```
![image](https://user-images.githubusercontent.com/32560510/159190773-00783ed9-dbb0-4fde-a971-6e582876abf7.png)

# Events
You can listen for events using the .event function which just calls the standard  ``addEventListener`` function. For example:
```html
<st-input value="myValue" id="myInput" label="Input" ></st-input>
```
```javascript
document.querySelector("#myInput").event("keyup", (e)=>{
    console.log(e.code)
})
```

# Styling
There's 3 ways you can style your components

## extraStyles attribute
```html
<st-checkbox label="Checkbox" extraStyles="
        .input-label {
            color:red;
        }
    ">
</st-checkbox>
```
![image](https://user-images.githubusercontent.com/32560510/159190151-216d4e2f-1c63-4827-8389-1f2b2369a8e5.png)
## customStyle attribute
```html
<st-checkbox label="Checkbox" customStyle="link/to/your/css/file.css"></st-checkbox>
```
## Global ``__$STAK``  variable
Create a global javascript variable named ``__$STAK`` with the following structure:
```javascript
__$STAK = {
   styles : {
      checkbox: `
            .input-label {
                color:red;
            }
        `
   }

}

```

This will apply globally for all labels of all ``<st-checkbox>`` components. This variable is read for all components as long as you follow this structure:
```javascript
__$STAK = {
   styles : {
      input: "<css here>", //for st-input,
      checkbox: "<css here>", //for st-checkbox
      accordion:"<css here>", //for st-accordion
      accordionTab:"<css here>", //for st-accordion-tab
      combo:"<css here>", //for st-combo
      datepicker:"<css here>", //for st-datepicker,
      textarea:"<css here>", //for st-textarea,
      timepicker:"<css here>", //for st-timepicker
      tabs:"<css here>", //for st-tabs
      tab:"<css here>", //for st-tab
      grouplist:"<css here>" //for st-grouplist
   }

}

```


