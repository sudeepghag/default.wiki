# **LWC**

Accessing map returned by Apex method:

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