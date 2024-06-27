# **LWC**

## Accessing map returned by Apex method:

```
const object1 = {
  a: 'somestring',
  b: 42,
};

for (const [key, value] of Object.entries(object1)) {
  console.log(`${key}: ${value}`);
}

for(const [k, v] of mapFieldsFound){
  console.log(k+':'+v);
}
```

## Datatable
* Cannot apply custom styling to using cell attributes; but can use SLDS classes
* For applying custom CSS classes: load CSS file using static resources and then use cell attributes

## LWC:ref
* used for giving unique identifier to the elments
* those elements can be accessed by this.refs.myElement
```
<div lwc:ref="myElement">
    <h1>title:</h1>
</div>
```
* Works only when lightning security is enabled