# A PNG Corrupt types documentation
Here i describe usage of `Corruptor.Corrupt()` method.
This method has 2 parameters:  
`PNGCorruptType corruptType` - type, this specifies the way of corrupt.   
`params int[] additional` - this is an array of parameters to corrupt.  
_Consider that if parameters is not specified, library will use defaults._  
_And if you want to specify them, you have to specify all_
## **Single Change**
**This type is changing a byte in a PNG's IDAT chunk.**  
  
_defaults:_  
count of changed bytes: 1  
in what IDATs byte is changed: all  
  
_parameters:_  
first: count of changed bytes, if zero, then using default  
second: count of chunks to change (from first), if zero, then using default
third: a Boolean, if true (int is not 0) you'll only hit one particular chunk


 