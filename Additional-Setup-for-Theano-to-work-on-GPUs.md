Create a “.theanorc” file in your home directory and enter the following lines:
```
[global]
floatX = float32
device = cuda0

[gpuarray]
preallocate = 0.75 
```

`floatX` sets the size of floating numbers.  
`device` can be changed to CPU if required.   
`preallocate` when set to 0 <= N <= 1, uses the specified fraction of the total GPU memory (the highest tested value for stable operation was 0.85).  
