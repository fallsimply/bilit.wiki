# Table of Contents
- [Template](#template)
- [Pull](#pull)
- [Populate](#populate)

# Template
Template
```
Hello, I'm {{name}} from {{City}}, {{from_state}}
```
Regular Expression
``` regex
Hello, I'm (?P<name>.*) from (?P<City>.*), (?P<from_state>.*)
```

# Pull
Method Header
``` go
func (t Template) Pull(input string) map[string]interface{}
```
Input
```
Hello, I'm John from Dallas, TX
```
Output
``` js
{
	name: "John",
	City: "Dallas",
	from_state: "TX"
}
```
[Template to Regex - Regex101](https://regex101.com/r/faPa7N/2)  
[String to Data - Regex101](https://regex101.com/r/YPDAUW/2)

# Populate
Method Header
``` go
func (t Template) Populate(data map[string]interface{}) string
```
Template
``` 
Hello, I'm {{name}} from {{City}}, {{from_state}}
```
Input
``` js
{
	name: "John",
	City: "Dallas",
	from_state: "TX"
}
```
Output
```
Hello, I'm John from Dallas, TX
```