# Setting values
### As an epoch timestamp (in ms):
```html
  <st-datepicker id="dp"  epoch="1649552211387" display="block" label="DatePicker"></st-datepicker>
```
Programatically:
```javascript
document.querySelector("#dp").setValueAsEpoch(1649552211387)

```
![image](https://user-images.githubusercontent.com/32560510/162596689-a8419fd5-e478-412f-9868-b841c7372b6f.png)

### As a date
```javascript
document.querySelector("#dp").setValue(new Date())

```
![image](https://user-images.githubusercontent.com/32560510/162596689-a8419fd5-e478-412f-9868-b841c7372b6f.png)

# Reading values
### As date
```javascript
let date = document.querySelector("#dp").getValue()

```

### As epoch in ms
```javascript
let epochTimestamp = document.querySelector("#dp").getEpoch()

```
# Changing the year interval
By default the datepicker years combo shows 10 years before and after the current year. If you'd like to change this you can use the yearInterval attribute, This will only show 5 years for example:

```html
 <st-datepicker id="dp"  yearInterval="5" display="block" label="DatePicker"></st-datepicker>
```
# Events
There are 3 events total:
1. dateChanged (called when you select a date from the datepicker)
2. monthChanged (called when you click the next or previous month button)
3. yearChanged (called when you select a year from the years combo)

All events will dispatch a CustomEvent object. You can access the .detail property to know what was changed. This property returns an object with the old vlaue and the new value. You can listen for these events using the .event function or by just specifying a function name as attribute.

## As attributes:
```html
<st-datepicker id="dp" 
  dateChanged="dateWasChanged"
  monthChanged="monthWasChanged"
  yearChanged="yearWasChanged"
  display="block" label="DatePicker">
</st-datepicker>
```
```javascript
function dateWasChanged(event){
   let data = event.detail;
   console.log("Date was changed from "+ data.old+ " to "+data.new );
}
function monthWasChanged(event){
   let data = event.detail;
   console.log("Month was changed from "+ data.old+ " to "+data.new );
}
function yearWasChanged(event){
   let data = event.detail;
   console.log("Year was changed from "+ data.old+ " to "+data.new );
}
```
## Using the event function
```javascript
let dataPicker= document.querySelector("#dp");
datePicker.event("dateChanged", event => {
   let data = event.detail;
   console.log("Date was changed from "+ data.old+ " to "+data.new );
});

datePicker.event("monthChanged", event => {
   let data = event.detail;
   console.log("Month was changed from "+ data.old+ " to "+data.new );
});

datePicker.event("yearChanged", event => {
   let data = event.detail;
   console.log("Year was changed from "+ data.old+ " to "+data.new );
});

```
# Changing month names

You may want to change the month names for localisation purposes. There are 2 ways you can do this.

1. You can use the "months" attribute (will have to be applied on each individual datepicker)
2. Or you can use the global ``__$STAK`` variable to automatically apply it for all ```<st-datepicker>``` on your page

### Option 1:
```html
<st-datepicker id="dp"  display="block"
   label="DatePicker"
   months="Janeiro,Fevereiro,Março,Abril,Maio,Junho,Julho,Agosto,Setembro,Outubro,Novembro,Dezembro">
</st-datepicker>
```
### Option 2
Create a global variable with the following structure:
```javascript
__$STAK = {
   attributes : {
     months : {
         datepicker : ["Janeiro","Fevereiro","Março","Abril","Maio","Junho","Julho","Agosto","Setembro","Outubro","Novembro","Dezembro"]
     }    
   }
}
```



