if a **variable** is used, there is a **high** posibility that the variable will be used again, or 
if an **address** is accessed recently, there is a **high** possibility that the **nearby** addresses will be accessed too.
For example,

**Temporal locality**
`for(int i=0;i<1000000;i++)`  
`{`  
	`sum += a;`  
`}`
The variable a is used again and again, so CPU should store it in cache.

**Spatial locality**
`int arr[1000];`

`for(int i=0;i<1000;i++)`
`{`
    `sum += arr[i];`
`}`
CPU will read not only a variable arr\[0], there is a high chance that the CPU will fetch
arr\[0..15\].
