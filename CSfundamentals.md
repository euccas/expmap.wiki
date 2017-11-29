# Computer Science Fundamentals

## Bits and Bytes

字节(Byte):通常将可表示常用英文字符8位二进制称为一字节。 

一个英文字母(不分大小写)占一个字节的空间，一个中文汉字占两个字节的空间． 

符号：英文标点2占一个字节，中文标点占两个字节． 

* one **char** (a-zA-Z .,!+ 0123456789) = 1 byte
* one **Chinese char** (including symbols) = 2 bytes

* one **integer**:
  * on 16 bit machine = 16 bits (2 bytes)
  * on 32 bit machine = 32 bits (4 bytes)
  * on 64 bit machine = 64 bits (8 bytes)

* 一个16进制的数
  * 等于4位二进制的数 (4 bits)，比如b = 1011, 一个字节是8bits (比如01010001)
  * 所以一个16进制的数是0.5 bytes
  * 2个16进制的数是1 byte

## Cache

### About Cache
[Intro to Cache](http://www.cs.umd.edu/class/sum2003/cmsc311/Notes/Memory/introCache.html)
### Write Through vs. Write Back
* Write Through: write to cache and write to the main memory at the same time
* Write Back: only write to main memory when the cache memory to be updated is removed from cache