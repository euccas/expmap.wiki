# Miscellaneous stuff I found useful

## Software Licenses: GPL, MIT, BSD

![Free software licenses](https://github.com/euccas/ExpMap/blob/master/images/free_software_licenses.png)

## What to learn from Open Source projects code ?

Read an article from Medium [here: What I learned from reading the Redux source code](https://medium.freecodecamp.org/what-i-learned-from-reading-the-redux-source-code-836793a48768?gi=400de0af871e).

* Does the code use any Lint tool?
* Native Methods
  * When I was looking at the “compose()” function, I ran into an Array method “reduceRight()” that I had never heard of. It made me wonder how many other native functions I haven’t learned.
* Descriptive function names
* How does it handle warnings and errors?
* How does the code improve performance?
* Any package management tool?

## Online Regular Expression Editor

* [Regex101, with code generator](https://regex101.com)
* [Rubular](http://rubular.com/)
* [Pythex](https://pythex.org/)

## Reduced Time vs. Speedup

| Reduced Time| Speedup | Computation
|:-------:|:----:|:--------:|
| 10% | 1.11 | 1/(1-10%) |
| 15% | 1.18 | 1/(1-15%) |
| 20% | 1.25 | 1/(1-20%) |
| 30% | 1.43 | 1/(1-30%) |
| 40% | 1.67 | 1/(1-40%) |
| 50% | 2.0  | 1/(1-50%) |
| 60% | 2.5  | 1/(1-60%) |
| 70% | 3.33 | 1/(1-70%) |
| 80% | 5    | 1/(1-80%) |
| 85% | 6.67 | 1/(1-85%) |
| 90% | 10   | 1/(1-90%) | 
| 95% | 20   | 1/(1-95%) |
| 99% | 100  | 1/(1-99%) |
| 99.5% | 200 | 1/(1-99.5% |

```
Reduced Time: (T'-T)/T = T'/T - 1 = R
Speedup: V'/V = T/T' = 1/(1 + R)
```

## Power of 2
```
1 GB = 1024 MB = 1024 * 1024 KB = 1024 * 1024 * 1024 Byte
1 GB = 2^10 MB = 2^20 KB = 2^30 Byte
1 GB = 0b1000000000000000000000000000000 Byte
1 GB = 0x40000000 Byte

4 GB = 4 * 2^30 Byte = 2^32 Byte
4 GB = 0b100000000000000000000000000000000 Byte
4 GB = 0x100000000 Byte

512 MB = 2^29 Byte
512 MB = 0b100000000000000000000000000000 Byte
512 MB = 0x20000000 Byte

128 MB = 2^27 Byte
128 MB = 0b1000000000000000000000000000 Byte
128 MB = 0x8000000 Byte

1 MB = 2^10 Byte
1 MB = 0b10000000000 Byte
1 MB = 0x400 Byte
```

