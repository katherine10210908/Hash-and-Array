# Dynamic Arrays
Dynamic arrays are arrays that can grow automatically, allocat aned rellocate memory as elemets are inserted, deleted from the array. In JavaScript and Python, they are the default arrays. 
Unlike static array, we do not declare a size when creating a DynArray.

## 1. Insertion
If size == capacity, resize
else: DynArray[size] = element 
      DynArray.size ++

## 2. Resize 
```
void resize(){
    int newCap = this.capacity *2;
    int[] newArr = new int [newCap];

    for (int i = 0; i < capacity ; i++){
        newArr[i] = this.arr[i];
    }
    this.arr = newArr;
}
```
Running Time: O(n)
Insetion and deletion are O(1) (if not in the middle, shiting would have been required)
