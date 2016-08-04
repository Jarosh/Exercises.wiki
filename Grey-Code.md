> 'Grey Code' is a binary system of encoding in which two successive values, differ at exactly one bit, i.e. the Hamming Distance between successive entities is 1. This kind of encoding is popularly used in Digital Communication systems for the purpose of error correction. 

> Let __GreyCodes(N)__ represent the GreyCode list for N-bits. 

> - GreyCodes(1) = 0, 1 (list for 1-bit codes, __in this order__)
> - GreyCodes(2) = 00, 01, 11, 10 (list for 2-bit codes, __in this order__)
> - GreyCodes(3) = 000, 001, 011, 010,110, 111, 101, 100 (list for 3-bit codes, __in this order__)

> There is a technique by which the list of (N+1) bit codes can be generated from (N)-bit codes.

> 1. Take the list of N bit codes in the given order and call it __List-N__
> 2. Reverse the above list (List-N), and name the new reflected list: Reflected-List-N
> 3. Prefix each member of the original list (List-N) with 0 and call this new list 'A'
> 4. Prefix each member of the new list (Reflected-List-N) with 1 and call this new list 'B'
> 5. The list of codes with N+1 bits is the concatenation of Lists A and B.

> A Demonstration of the above steps: Generating the list of 3-bit Grey Codes from 2-Bit Grey Codes:

> 1. __2-bit list of codes:__ 00, 01, 11, 10
> 2. __Reverse/Reflect the above list:__ 10, 11, 01, 00
> 3. __Prefix Old Entries with 0:__ 000, 001, 011, 010
> 4. __Prefix Reflected List with 1:__ 110, 111, 101, 100
> 5. __Concatenate the lists obtained in the last two steps:__ 000, 001, 011, 010, 110, 111, 101, 100

> __Your Task__

> Your task is to display the last N 'GreyCodes' from the list of GreyCodes for N-bits. __If possible, try to identify a way in which this list can be generated in a more efficient way, than iterating through all the generation steps mentioned above.__ More efficient or optimized solutions will receive higher credit.

> __Input Format__

> A single integer N.

> __Output Format__

> N lines, each of them with a binary number of N-bits. These are the last N elements in the list of GreyCodes for N-bits.

> __Input Constraints:__ 1 <= N <= 65

> __Sample Input #1:__ 1
 
> __Sample Output #1:__ 1 

> __Explanation for Sample #1:__ Since N = 1, this is the (one) last element in the list of Grey Codes of 1-bit length.

> __Sample Input #2:__ 2

> __Sample Output #2:__ 11 10

> __Explanation for Sample #2:__ Since N = 2, these are the two last elements in the list of Grey Codes of 2-bit length.

> __Sample Input #3:__ 3

> __Sample Output #3:__ 111 101 100

> __Explanation for Sample #3:__ Since N = 3, these are the three last elements in the list of Grey Codes of 3-bit length 

***

More reading: https://en.wikipedia.org/wiki/Gray_code

The whole solution can be done with bitwise opearions and a bit of magic.

```php
function solution($n) {
    echo 0 . ' ';
}
```