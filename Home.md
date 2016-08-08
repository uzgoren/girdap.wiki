*girdap* consists of set of c++ classes (following c++11 standard) that helps solving problems involving differential operators in space and time. Space is defined by a grid. There is no coded limit to the number of grids a single code can have. Even though not yet implemented, one of the goals of this project is to allow automated interaction between grids, each of which can be governed by a different set of differential equations. 

Most conservation equations have following operators:

```Matlab
    a = 1;
    b = 1; 
    for i = 1:N
    a = a+1
    end
```

