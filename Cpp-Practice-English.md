# C++ Practice - Core Skills

English adaptation of 《练习题》 · C++14. Console prompts have been removed. The last example follows the clockwise rule in the text, correcting the original screenshot. Difficulty ratings are estimates.

## 1. Choose one answer

Which declaration is valid inside a function?

A. `double _a=1-.1e-1;`

B. `double b=1+5e2.5;`

C. `long do=0xfdaL;`

D. `float 2_and=1-e-3;`

## 2. Choose one answer

Given `int a(2), b(3);`, evaluate `a || ++b && 0`. What are the numerical value of the expression and the final value of `b`, in that order?

A. 2, 4

B. 1, 4

C. 1, 3

D. 2, 3

## 3. Choose one answer

For two distinct integers `k` and `n`, which statement has the same effect as `k=n++;`? Assume no overflow.

A. `k=n, ++n;`

B. `n=n+1, k=n;`

C. `k=++n;`

D. `k+=n+1;`

## 4. Choose one answer

For an integer `i`, how many iterations does `while (i=3) i--;` perform when traced according to the loop condition?

A. 0

B. 1

C. 3

D. It never reaches a false condition.

## 5. Choose one answer

Which statement about function parameters is correct?

A. A prototype may omit parameter types.

B. Actual arguments and formal parameters always share storage.

C. Every parameter lives for the entire program.

D. A parameter can receive its initial value when the function is called.

## 6. Choose one answer

Start each option independently with `int a[]={1,2,3,4,5,6,7}, *p=a, *q=&a[5];`. Which expression does **not** evaluate to 5?

A. `*q--`

B. `*--q`

C. `--*q`

D. `q-p`

## 7. Choose one answer

Which function declaration is invalid on its own?

A. `int function(int m, int n);`

B. `int function(int, int);`

C. `int function(int m=3, int n);`

D. `int function(int &m, int n);`

## 8. Choose one answer

What does this function do? Assume a valid null-terminated source and a separate destination with sufficient space.

```cpp
void fun(char s1[], char *s2) {
    while (*s2++ = *s1++);
}
```

A. Compares strings

B. Copies a string

C. Concatenates strings

D. Reverses a string

## 9. Choose one answer

Which statement about C++ constructors is **false**?

A. A constructor cannot declare a void return type.

B. Creating an object can invoke its constructor automatically.

C. Constructors cannot be overloaded.

D. A constructor declaration uses the class name.

## 10. Choose one answer

Assume `MyClass` has an accessible default constructor. How many times is it invoked by `MyClass a[4], *p[5];`?

A. 2

B. 5

C. 4

D. 9

## 11. Choose one answer

Which statement about base and derived classes is correct?

A. A class can have at most one direct base class.

B. A derived member function can access every base member directly.

C. The derived constructor must call the base constructor in its body.

D. A derived class can define new members in addition to inherited ones.

## 12. Choose one answer

Which base member can unrelated external code normally access through a derived object? Assume no extra using declarations or friendship.

A. A public member under public inheritance

B. A private member under public inheritance

C. A protected member under public inheritance

D. A public member under private inheritance

## 13. Choose one answer

Which statement about dynamic dispatch in C++ is **false**?

A. It relies on virtual functions.

B. The dynamic type can determine the implementation at run time.

C. A base pointer or reference can dispatch a call to a derived override.

D. The selected override is always determined solely by the static type at compile time.

## 14. Choose one answer

Given `int a=400; fstream aa("bb.txt", ios::out);`, which statement writes the decimal text `400` to the open file? Assume default formatting and normal standard output.

A. `cout << a;`

B. `aa << a;`

C. `bb << a;`

D. `aa.put(a);`

## 15. Predict the output

Write the exact standard output of this C++14 program.

```cpp
#include <iostream>
#include <cstring>
using namespace std;

int main() {
    int a=1, b=5, c=0, d=3;
    int x1=(a && b || (++c));
    int x2=++a || ++b && ++c;
    a=-1;
    int x3=++a && ++b && ++c;
    int x4=a>b ? a+1 : c<d ? c+3 : d+1;
    cout << x1 << " " << x2 << " " << c << " " << x4 << endl;
}
```

## 16. Predict the output

Write the exact standard output of this C++14 program.

```cpp
#include <iostream>
#include <cstring>
using namespace std;

int main() {
    for (int i=1; i<=4; i++) {
        for (int j=1; j<=4-i; j++) cout << "+";
        for (int k=0; k<=2*i+1; k++)
            if (k<=3) cout << "$";
            else cout << "*";
        cout << endl;
    }
}
```

## 17. Predict the output

Write the exact standard output of this C++14 program.

```cpp
#include <iostream>
#include <cstring>
using namespace std;

int main() {
    int i, j, k[26]={0};
    char s[]="I love c++ very much!";
    for (i=0; s[i]; i++)
        if (s[i]>='a' && s[i]<='z') k[s[i]-'a']++;
    for (j=0,i=1; i<26; i++)
        if (k[i]>k[j]) j=i;
    cout << char(j+'a') << ' ' << k[j] << endl;
}
```

## 18. Predict the output

Write the exact standard output of this C++14 program.

```cpp
#include <iostream>
#include <cstring>
using namespace std;

int f(int n, int s[]) {
    static int m=s[n];
    return m+s[n];
}
int main() {
    int s[]={5,4,3,2,1};
    for (int i=1; i<=3; i++) cout << f(i,s) << endl;
}
```

## 19. Predict the output

Write the exact standard output of this C++14 program.

```cpp
#include <iostream>
#include <cstring>
using namespace std;

class A {
    int a;
public:
    A(int i=0): a(i) { cout << a << "constructor\n"; }
    ~A() { cout << a << "distructor\n"; }
};
class B : public A {
    A a;
    int b;
public:
    B(int i=1,int j=2): a(i), b(j) { cout << b << "constructor\n"; }
    ~B() { cout << b << "distructor\n"; }
};
int main() {
    B ob1;
    A ob2;
}
```

## 20. Predict the output

Write the exact standard output of this C++14 program.

```cpp
#include <iostream>
#include <cstring>
using namespace std;

class stud {
    char *name;
    float s[3];
public:
    stud(const char *n, float p1[3]);
    ~stud();
    void print() {
        cout << name << " scores:";
        for (int i=0; i<3; i++) cout << " " << s[i];
        cout << endl;
    }
};
stud::stud(const char *n, float p1[3]) {
    name=new char[strlen(n)+1];
    strcpy(name,n);
    for (int i=0; i<3; i++) s[i]=p1[i];
    cout << "constructor" << endl;
}
stud::~stud() {
    if (name) delete[] name;
    name=0;
    cout << "destructor" << endl;
}
int main() {
    float ss[3]={75,86,98};
    stud p1("li",ss);
    p1.print();
}
```

## 21. Repeated Digits

Read integers until the first value from 10 through 10000 inclusive. Print YES if all its digits are identical and NO otherwise. A valid value is guaranteed. Do not print a prompt.

Fill the four blanks in order. The semicolons shown are already supplied.

```cpp
#include <iostream>
#include <fstream>
#include <cstdlib>
using namespace std;
int main() {
    int a,r1,r2;
    do { cin >> a; } while ([1]____);
    do {
        r1=a%10;
        [2]____;
        a/=10;
    } while ([3]____);
    if ([4]____) cout << "NO";
    else cout << "YES";
}
```

## 22. Replace a Suffix

Read two lines st and dt, then a non-space character toFind that occurs in st. Keep st through the first occurrence of toFind and replace everything after it with dt. Print the resulting line. Each string, including the result, fits in 79 characters.

Fill the four blanks in order. The semicolons shown are already supplied.

```cpp
#include <iostream>
#include <fstream>
#include <cstdlib>
using namespace std;
void stcpy(char *d, char *s, char c) {
    for (; [1]____; s++);
    while (*d) {
        *++s=*d;
        [2]____;
    }
    [3]____;
}
int main() {
    char st[80],dt[80],toFind;
    cin.getline(st,80);
    cin.getline(dt,80);
    cin >> toFind;
    [4]____;
    cout << st << endl;
}
```

## 23. Uppercase File

Read a line of at most 99 ASCII characters ending in an exclamation mark. Write everything before the first ! to `test.txt`, converting lowercase English letters to uppercase. Keep spaces and punctuation. Do not print to the console. Use one statement or expression per blank and no comma operators.

Fill the four blanks in order. The semicolons shown are already supplied.

```cpp
#include <iostream>
#include <fstream>
#include <cstdlib>
using namespace std;
int main() {
    char str[100];
    int i=0;
    [1]____;
    if (!f) exit(1);
    cin.getline(str,100);
    while (str[i] && [2]____) {
        if (str[i]>='a' && str[i]<='z') [3]____;
        f.put(str[i]);
        [4]____;
    }
    f.close();
}
```

## 24. First Maximum

The head node is a sentinel. Return the zero-based index of the first largest character and store that character in x. Return -1 for an empty list. The driver reads a line of up to 80 ASCII letters and prints the index followed by the character, if any.

Fill the four blanks in order. The semicolons shown are already supplied.

```cpp
#include <iostream>
#include <fstream>
#include <cstdlib>
using namespace std;
struct Node { char data; Node *next; };
class Chain {
public:
    Node *head;
    int Maxnode(char &);
};
int Chain::Maxnode(char &x) {
    int i,j;
    Node *p,*q;
    if ([1]____) return -1;
    i=0; p=head->next; x=p->data; j=1;
    [2]____;
    while (q!=NULL) {
        if (p->data<q->data) { p=q; i=j; x=q->data; }
        [3]____;
        j++;
    }
    [4]____;
}
```

## 25. Clockwise Matrix

Implement only `void fun(int input[9], int output[3][3])`. Put one maximum in the center. Place the eight remaining values in nondecreasing order clockwise around the perimeter, starting at the top left and moving right. Keep repeated values. The driver reads nine signed 32-bit integers and prints three rows. The standard headers <algorithm> and <iostream> are provided.

Example input

```
9 12 3 -8 12 4 20 -16 7
```

Example output

```
-16 -8 3
12 20 4
12 9 7
```

# Answer key

### 1

A

The literal `.1e-1` is 0.01. An exponent needs integer digits, `do` is a keyword, and an identifier cannot start with a digit.

### 2

C

The left operand of `||` is true. The right operand is skipped, so `b` stays 3 and the Boolean result converts to 1.

### 3

A

Postfix increment yields the old value. The comma operator assigns that value to `k` before incrementing `n`.

### 4

D

Each test assigns 3 to `i`. The decrement makes it 2, but the next test assigns 3 again.

### 5

D

A value parameter is initialized from the argument on each call. A prototype may omit parameter names, but types are required.

### 6

A

`*q--` reads 6 from the old pointer. `*--q` reads element 4, `--*q` reduces 6 to 5, and the pointer difference is 5.

### 7

C

After an ordinary parameter with a default argument, each following ordinary parameter must also have a default available.

### 8

B

Each test assigns one character from `s1` to `s2` and advances both pointers. Copying the terminating zero ends the loop.

### 9

C

A class may define multiple constructors with different parameter lists. Constructors have no return type.

### 10

C

The first array contains four objects. The second contains pointers only.

### 11

D

C++ permits multiple inheritance. Private base members are restricted, and base construction finishes before the derived constructor body begins.

### 12

A

Public inheritance preserves public access. Private inheritance makes inherited public members private in the derived class.

### 13

D

An unqualified virtual call can select the final overrider according to the dynamic type of the object.

### 14

B

Formatted insertion writes the digits to `aa`. The function `put` writes a single character.

### 15

```text
1 1 0 3
```

The first two expressions short-circuit on true. The third starts with `++a` yielding zero, so `c` is never incremented. The conditional selects `c+3`.

### 16

```text
+++$$$$
++$$$$**
+$$$$****
$$$$******
```

The rows begin with 3, 2, 1 and 0 plus signs. The first four values of `k` print dollar signs. The remaining iterations print 0, 2, 4 and 6 stars.

### 17

```text
c 2
```

The letters c, e and v occur twice. The strict comparison keeps the alphabetically earliest maximum.

### 18

```text
8
7
6
```

The first call initializes `m` to 4. Each call adds the current array entry to the same 4.

### 19

```text
0constructor
1constructor
2constructor
0constructor
0distructor
2distructor
1distructor
0distructor
```

Construct the base, then the member, then the derived body, and finally `ob2`. Destruction reverses that order. The spelling `distructor` is part of the printed text.

### 20

```text
constructor
li scores: 75 86 98
destructor
```

Construction copies the name and scores. The print method runs once. The local object is destroyed when main returns.

### 21

```cpp
a<10 || a>10000
r2=(a/10)%10
a>=10 && r1==r2
r1!=r2
```

Compare the last two digits before each division by ten. Stop at the first mismatch or when only one digit remains. The last comparison determines the answer.

### 22

```cpp
*s!=c
++d
*++s='\0'
stcpy(dt,st,toFind)
```

Leave s on the matching character. Advance before writing each new character, then write the null terminator even if dt is empty.

### 23

```cpp
ofstream f("test.txt")
str[i]!='!'
str[i]-='a'-'A'
++i
```

Open the output stream, stop before the delimiter and advance exactly once per character. Only lowercase letters need the ASCII case offset.

### 24

```cpp
head->next==nullptr
q=p->next
q=q->next
return i
```

Start with the first real node as the best candidate. Use a strict comparison to keep the earliest maximum. Advance the scan pointer and index together.

### 25

```cpp
void fun(int input[9], int output[3][3]) {
    std::sort(input,input+9);
    int pos[9]={0,1,2,5,8,7,6,3,4};
    for(int i=0;i<9;i++) output[pos[i]/3][pos[i]%3]=input[i];
}
```

Sort once. Reserve index 8 for the center. Walk the top row, the right edge, the bottom row in reverse and the left edge. The bottom-left cell receives index 6.
