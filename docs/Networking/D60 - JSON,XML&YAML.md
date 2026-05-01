---
tags:
  - CCNA
---

#### Data Serialization
- process convert data into standardized format/structure that can be store/transmit/reconstructed later
#### JSON
- standardized in RFC 8259
- open standard file format and data interchange format
- language-independent many programming language able to generate and read JSON data
- whitespace is does not matter
- key is always a string
- Primitive data
	- String
	- number
	- boolean
	- null
- structured data
	- object/dictionary(key-value pair)
	- array(series of values)
```json
{
	"name": "SW1",
	"interface": "g0/0",
	"switchport": true
}
```
#### XML
- develop as markup language now used for data serialization
- whitespace does not matter
```xml
<name>SW1</name>
<interface>g0/0</interface>
<switchport>true</switchport>
```  
#### YAML
- originally for markup but it's can be use for data serialization
- whitespace and indentation is very important
- start with --- and - use to indicate list
```YAML
---
switch:
- name: sw1
  interface: g0/0
  switchport: true
```