# Redis笔记

###Redis是什么？

各种各样的理解，key-value store，memory database，data structure server，可持久化的cache等等，理解不同用法也不同，Redis的key值是字符串类型，且不包括\n,\t，' '等，正常的字符串
value的值可以是String，Hash，List，set，和Zset这几种类型

### String
上限1G字节，二进制安全，其他没什么好讲的，具体指令查手册
String不是char *，而是sds数据结构

struct sds {

   int len;

   int free;

   char *buff;

}
int len为字符串长度，free是空余空间，扩充空间的方法类似vector，扩两倍。

### Hash
String类型的field和value的映射表

Hash 特别适合用于存储对象。相对于将对象的每个字段存成单个string 类型。将一个对象存储在hash 类型中会占用更少的内存，并且可以更方便的存取整个对象，field或者value的大小在限制内是用的zipmap/ziplist数据结构实现的

普通Hash，当hashtable大密度达到一定程度时，就要进行rehash，rehash是一种循序渐进的过程

### List
用双向链表实现，在大小比较小时采用ziplist实现

### Set和Zset
Set由intset以及dict来实现，而Zset由ziplist或者skiplist来实现

