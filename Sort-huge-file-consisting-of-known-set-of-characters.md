> Given: huge (few GB+) text file that consists of digits from 0 to 9.
> Task: print content to a console in a sorted order in optimal time. 

***

Firstly you'll have to load all the file content into a string, then sort in in memory by applying any sort algorithm that you're able to implement from scratch, than... Just kidding :)

- Read file stream character by character in a loop.
- Count number of entries of every character.
- Print characters from the smallest to the biggest in a quantity depending on saved counters.
- Voilà! That's all. No bubble sort, no quick sort, no any other actual sorting applied at all.

***

**PHP**

```php
function sort_file() {
    
}
```