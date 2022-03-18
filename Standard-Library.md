# 1. String
 ## Functions

`string join(const array<string> &in arr, const string &in delimiter)`
Concatenates the strings in the array into a large string, separated by the delimiter.

`int64 parseInt(const string &in str, uint base = 10, uint &out byteCount = 0)`

`uint64 parseUInt(const string &in str, uint base = 10, uint &out byteCount = 0)`
Parses the string for an integer value. The base can be 10 or 16 to support decimal numbers or hexadecimal numbers. If byteCount is provided it will be set to the number of bytes that were considered as part of the integer value.

`double parseFloat(const string &in, uint &out byteCount = 0)`
Parses the string for a floating point value. If byteCount is provided it will be set to the number of bytes that were considered as part of the value.

`string formatInt(int64 val, const string &in options = '', uint width = 0)`

`string formatUInt(uint64 val, const string &in options = '', uint width = 0)`

`string formatFloat(double val, const string &in options = '', uint width = 0, uint precision = 0)`

The format functions takes a string that defines how the number should be formatted. The string is a combination of the following characters:

* l = left justify
* 0 = pad with zeroes
* \+ = always include the sign, even if positive
* space = add a space in case of positive number
* h = hexadecimal integer small letters (not valid for formatFloat)
* H = hexadecimal integer capital letters (not valid for formatFloat)
* e = exponent character with small e (only valid for formatFloat)
* E = exponent character with capital E (only valid for formatFloat)

Examples:

```
  // Left justify number in string with 10 characters
  string justified = formatInt(number, 'l', 10);
```

```
  // Create hexadecimal representation with capital letters, right justified
  string hex = formatInt(number, 'H', 10);
```

```
  // Right justified, padded with zeroes and two digits after decimal separator
  string num = formatFloat(number, '0', 8, 2);
```

 ## Methods

`uint length() const`
Returns the length of the string.

`void resize(uint)`
Sets the length of the string.

`bool isEmpty() const`
Returns true if the string is empty, i.e. the length is zero.

`string substr(uint start = 0, int count = -1) const`
Returns a string with the content starting at start and the number of bytes given by count. The default arguments will return the whole string as the new string.

`void insert(uint pos, const string &in other)`
Inserts another string other at position pos in the original string.

`void erase(uint pos, int count = -1)`
Erases a range of characters from the string, starting at position pos and counting count characters.

`int findFirst(const string &in str, uint start = 0) const`
Find the first occurrence of the value str in the string, starting at start. If no occurrence is found a negative value will be returned.

`int findLast(const string &in str, int start = -1) const`
Find the last occurrence of the value str in the string. If start is informed the search will begin at that position, i.e. any potential occurrence after that position will not be searched. If no occurrence is found a negative value will be returned.

`int findFirstOf(const string &in chars, int start = 0) const`

`int findFirstNotOf(const string &in chars, int start = 0) const`

`int findLastOf(const string &in chars, int start = -1) const`

`int findLastNotOf(const string &in chars, int start = -1) const`

The first variant finds the first character in the string that matches on of the characters in chars, starting at start. If no occurrence is found a negative value will be returned.

The second variant finds the first character that doesn't match any of those in chars. The third and last variant are the same except they start the search from the end of the string.

Note
These functions work on the individual bytes in the strings. They do not attempt to understand encoded characters, e.g. UTF-8 encoded characters that can take up to 4 bytes.

`array<string>@ split(const string &in delimiter) const`

Splits the string in smaller strings where the delimiter is found.

# 2. Arrays

Declare array variables with the array identifier followed by the type of the elements within angle brackets. E.g.,

`array<int> a;` // A zero-length array of integers

`array<int> b(3);` // An array of integers with 3 elements

`array<int> c(3, 1);` // An array of integers with 3 elements, all set to 1 by default

`array<int> d = {5,6,7};` // An array of integers with 3 elements with specific values

`array<array<int>> a;` // An empty array of arrays of integers

`array<array<int>> b = {{1,2},{3,4}}` // A 2 by 2 array with initialized values

## Operators

`= assignment`

The assignment operator performs a shallow copy of the content.

`[] index operator`

The index operator returns the reference of an element allowing it to be inspected or modified. If the index is out of range, then an exception will be raised.

`==, != equality`

Performs a value comparison on each of the elements in the two arrays and returns true if all match the used operator.

## Methods

`uint length() const`

Returns the length of the array.

`void resize(uint)`

Sets the new length of the array.

`void reverse()`

Reverses the order of the elements in the array.

```
void insertAt(uint index, const T& in value)
void insertAt(uint index, const array<T>& arr)
```

Inserts a new element, or another array of elements, into the array at the specified index.

`void insertLast(const T& in)`

Appends an element at the end of the array.

`void removeAt(uint index)`

Removes the element at the specified index.

`void removeLast()`

Removes the last element of the array.

`void removeRange(uint start, uint count)`

Removes count elements starting from start.

```
void sortAsc()
void sortAsc(uint startAt, uint count)
```

Sorts the elements in the array in ascending order. For object types, this will use the type's opCmp method.

The second variant will sort only the elements starting at index startAt and the following count elements.

```
void sortDesc()
void sortDesc(uint startAt, uint count)
```
These does the same thing as sortAsc except sorts the elements in descending order.

`void sort(const less &in compareFunc, uint startAt = 0, uint count = uint(-1))`
This method takes as input a callback function to use for comparing two elements when sorting the array.

The callback function should take as parameters two references of the same type of the array elements and it should return a bool. The return value should be true if the first argument should be placed before the second argument.

```
  array<int> arr = {3,2,1};
  arr.sort(function(a,b) { return a < b; });
```

The example shows how to use the sort method with a callback to an anonymous function.

Here's another example where the callback function is declared explicitly:

```
  bool lessForInt(const int &in a, const int &in b)
  {
    return a < b;
  }
  bool lessForHandle(const obj @&in a, const obj @&in b)
  {
    return a < b;
  }
  void sortArrayOfInts(array<int> @arr) { arr.sort(lessForInt); }
  void sortArrayOfHandles(array<obj@> @arr) { arr.sort(lessForHandle); }
```

`int find(const T& in)`

`int find(uint startAt, const T& in)`

These will return the index of the first element that has the same value as the wanted value.

For object types, this will use the type's opEquals or opCmp method to compare the value. For arrays of handles any null handle will be skipped.

If no match is found the methods will return a negative value.

`int findByRef(const T& in)`

`int findByRef(uint startAt, const T& in)`

These will search for a matching address. These are especially useful for arrays of handles where specific instances of objects are desired, and not just objects that happen to have equal value.

If no match is found the methods will return a negative value.

Script example
```
  int main()
  {
    array<int> arr = {1,2,3}; // 1,2,3
    arr.insertLast(0);        // 1,2,3,0
    arr.insertAt(2,4);        // 1,2,4,3,0
    arr.removeAt(1);          // 1,4,3,0
    arr.sortAsc();            // 0,1,3,4
    int sum = 0;
    for( uint n = 0; n < arr.length(); n++ )
      sum += arr[n];
    return sum;
  }
```

# 3. datetime

## Methods

`uint get_year() const property`

Returns the year of the date stored in the object.

`uint get_month() const property`

Returns the month of the date stored in the object. The range is 1 to 12, i.e. 1 is January, 12 is December, and so on.

`uint get_day() const property`

Returns the day of the month of the date stored in the object.

`uint get_hour() const property`

Returns the hour of the time stored in the object. The range is 0 to 23.

`uint get_minute() const property`

Returns the minute of the time stored in the object. The range is 0 to 59.

`uint get_second() const property`

Returns the second of the time stored in the object. The range is 0 to 59.

`bool setDate(uint year, uint month, uint day)`

`bool setTime(uint hour, uint minute, uint second)`

Sets the date or time. Returns true if the specified date or time is valid. Does not modify the object if not valid.

Reference: AngelScripts