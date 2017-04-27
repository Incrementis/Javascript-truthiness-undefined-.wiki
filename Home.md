# Welcome to the Javascript-truthiness-undefined- wiki!

Like many other languages, javascript has _**boolean**_ data types which are used to falsfiy statements. 
Most Javascript values are inherent _**true**_ (truthy).

The following operators are examples which work with _**boolean**_ values, but actually accept any values:

|**Operator**|**Name**    |
|------------|------------|
|"_**if**_"  |if statement|
|"_**\|\|**_"|Logical OR  |
|"_**&&**_"  |Logical AND |

Beside the inherent truthy values, there exist exactly seven falsy ones. These are:

|**Value**        |**Description**                          |
|-----------------|-----------------------------------------|
|"_**false**_"    |_**boolean**_ value                      |
|"_**0**_"        |_**number**_ value                       |
|"_**-0**_"       |_**number**_ value                       |
|"_**""**_"       |Empty _**string**_ value                 |
|"_**NaN**_"      |Not a Number                             |
|"_**null**_"     |Absence of any object value              |
|"_**undefined**_"|Variable has not been assigned a value   |

The values empty _**string**_ and _**0**_ could be troublesome. As an example a sample of the function _**unwanted**_ in "**truthiness.js**" shall be taken:

```javascript
function unwanted(first, second)
{
	
	if(!first)
	{
		first = 200;
	}
		
	if(!second)
	{
		second = 300;
	}
	
}
```
Giving the parameters "_**first**_" and "_**second**_" the value of empty _**string**_ and/or _**0**_ will activate the definition of the _**if**_ statements. 

## Content

The user interaction part after setting some input value should looks like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No Image found!](https://github.com/Incrementis/Javascript-truthiness-undefined-/blob/master/wiki_images/Figure1.jpg)


STILL IN WORK!!