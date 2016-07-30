> Write a function that accepts 2 arrays. The arrays contain numbers and each input array is already sorted in increasing order. The function should create and return another array which contains all of the numbers that are in the 2 input arrays. The numbers in the returned array should also be sorted in increasing order. The goal is to write code that executes as fast as possible for large arrays.

> For example if the input arrays are [1,2,5] and [2,3] then the result should be [1,2,2,3,5]

***

**JavaScript**

Most of the time until input arrays are assumed to be extremely huge and/or until our target function is used too often all over the code, I'd use just something like this without even thinking if input arrays was pre-sorted or not:

```javascript
function mergeOrdered(arr1, arr2) {
    var r = arr1.concat(arr2);
    r.sort();
    return r;
}
```

But of course it's not the answer that an author of the initial task had in his mind )) Thus here's 
the most effective way I could come up with so far:

```javascript
function mergeOrderedEffectively(arr1, arr2) {
    var r = [];
    for (var i=0, i1=0, i2=0, l1=arr1.length, l2=arr2.length, l=l1+l2; i<l; i++) {
        // r[i]=... believed to be faster way of appeding elements to an array ab. half a decade ago,
        // however JS engines of most major browsers changed drsatically and now Array.push() would work as fine or even better
        if ( i1 >= l1 )
            r.push( arr2[i2++] );
        else
        if ( i2 >= l2 )
            r.push( arr1[i1++] );
        else
            r.push( (arr1[i1]<arr2[i2]) ? arr1[i1++] : arr2[i2++] );
    }
    return r;
}
```

As you may see here I'm just running a cycle with a number of iterations equal to the sum of lengths of two input arrays. On every iteration a suitable next value (the least one) from one of two input arrays is appended to the resulting array and appropriate pointer of a corresponding input array is being incremented.

Complexity of such approach is at ab. O( n ) (where 'n' stays for resulting array length). Few ticks of processor time gained when input arrays lengths was put into variables inside of for-loop init statement once instead of taking 'length' property on every iteration.