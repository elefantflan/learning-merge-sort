possible tools:
1. array.sort
2. array.concat
3. array.slice

two processes:
1. breaking down
2. sorting and mergings

recursive:
1. repeat until array contain one element
2. repeat until first and second half compared, sorted, and merged


LOG
10-20-25:
1. mergeSort is able to return the array when the length is less than or equal to 1.
2. created a variable half to get half length of input array.
3. tried to use mergeSort within mergeSort by splicing(0,half) to get sorted items. This resulted in getting only the first element within the array (after dividing halves into halves)
4. * what I need to figure out is: how to create a tree branch effect so that we not only get the first element within the array, but all elements in its own respective array.
4a. try printing an array with arrays with one element