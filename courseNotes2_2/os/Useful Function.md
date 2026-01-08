此笔记用于记录在完成oslab时需要用到的有用的函数及其用法
### 基本函数
```
printf()与scanf()
//%d:有符号整数，%u:无符号整数，%ld:有符号长整数，%f:浮点数，%.2f:精确到小数点后两位的浮点数，%c:字符，%s:字符串，%p:指针(十六进制)

int snprintf(char *str, size_t size, const char *format, ...);
//str为输出缓冲区指针，函数会把格式化后的字符串写入这里。size为缓冲区大小，写入时必须以'\0'收尾，若实际长度大于等于size会被截断。format为与printf相同的格式控制字符串，后面跟可变参数。返回实际尝试写入的字符数(不含'\0')

int fflush(FILE *stream);
//将输出流缓冲区中尚未写入底层文件描述符的数据立即“冲刷”出去

int fprintf(FILE *stream, const char *format, ...);
//向指定文件流stream写入格式化字符串，与printf类似，但输出目标不限于标准输出

ssize_t write(int fd, const void *buf, size_t count);
//需包含头文件unistd.h，尝试将字符串buf基于文件描述符fd写入文件，写入count个字符，成功则返回实际写入的字符数

int mkstemp(char *templ);
//需包含头文件stdlib.h或unistd.h，生成并打开唯一的临时文件，在templ字符串中填入足够多的连续X，通常至少6个，例如"/tmp/myapp-XXXXXX"，函数会用随机字符替换所有X，成功时返回该文件的文件描述符
//变体有int mkstemps(char *templ, int suffixlen);用于创建并打开带后缀的临时文件，suffixlen为后缀长度(算上.)

void *dlopen(const char *filename, int flag);
//需包含头文件dlfcn.h，用于在运行时动态加载共享库(.so文件)，filename为要加载的共享对象路径，flag为控制加载模式，可按位或。默认可选择RTLD_LOCAL

void *dlsym(void *handle, const char *symbol);
//需包含头文件dlfcn.h，用于从dlopen加载的共享库中查找某个符号(通常是函数或变量)的地址，handle是从dlopen返回的句柄，symbol是要查找的符号名。成功则返回该符号的地址void *
```
### 字符串相关
```
char *fgets(char *str, int n, FILE *stream);
//str指向用于储存的字符数组，n为读取的字符最大数量(包含'\0')，stream为文件描述符，可以是stdin或者打开的文件指针之类的

size_t strlen(const char *s);
//需要包含头文件string.h，s指向一串以'\0'结尾的字符串，返回第一个'\0'之前的字符的数量，即s[strlen[s]]='\0'
//size_t为无符号正数类型

int strcmp(const char *s1, const char *s2);
//需要包含头文件string.h，s1与s2都指向一个以'\0'结尾的字符串，比较二者的字典序，若s1字典序比s2小则返回小于0的值，若相等则返回0，反之则返回一个大于0的值
//字典序即为“按照字典的方式排序”，比较第一个字符，不相等则判断大小，相等则比较下一个，以此类推
//变体有strncmp，多加了第三个参数size，只比较前size个字符

char *strchr(const char *s, int c);
//查找字符串s中第一个出现字符c(以int类型传入)的字符，并返回该字符指针，未找到则返回NULL
//变体有strrchr，返回的是该字符在字符串中最后一次出现的位置
```
### 命令行参数提取
main函数的参数argc代表命令行参数的数量，至少为1，$argv[]$是一个数组指针，$argv[0]$通常是程序的路径或名称，由操作系统提供，$argv[1]到argv[argc-1]$是后续命令行参数，$argv[argc]$必须是NULL
```
int getopt(int argc,char *argv[],char *s);
//使用例子：opt = getopt(argc, argv, "ab:c")，代表有-a，-b(带参数)，-c三个选项，其中某个字符后加:代表带参数，加::代表参数可选，获得的参数会存放在全局变量optarg中。成功读取则opt即为参数，否则返回-1

int getopt_long(int argc,char *argv[],char *s,struct option *long_options[],NULL);
//需要构造long_options,使用例子如下：
 static struct option long_options[] = {
        {"help",    no_argument,       NULL, 'h'},
        {"output",  required_argument, NULL, 'o'},
        {"verbose", no_argument,       NULL, 'v'},
        {NULL,      0,                 NULL,  0 }
    };
opt = getopt_long(argc, argv, "ho:v", long_options, NULL)
//long_options[]中，第一个name为长名称选项，第has_arg二个表示参数需求，no_argument表示不需要参数，required_argument表示需要参数，第三个*flag非NULL则getopt_long返回0并将val赋给*flag，第四个val为短字符选项或返回值
```
### 报错

```
void assert(bool cond);
//若cond为假，则向标准错误输出错语（包括断言失败表达式、文件名和行号），并调用 `abort()` 终止程序；

void perror(const char *s);
//需包含头文件cstdio，将最近一次系统调用或库函数失败时产生的错误码errno(需包含头文件cerrno)所对应的错误信息(由strerror(errno)给出)输出到标准错误流，前面加上用户自定义的前缀s

void exit(int status);
//立即终止程序执行，刷新并关闭所有标准I/O流
```