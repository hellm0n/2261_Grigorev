# Python Часть 4

## Задание 1

```py
n = int(input())
k = 0
m = 1

while k < n:
    m += 1
    c = 0
    for i in range(2, int(m ** 0.5) + 1):
        if m % i == 0:
            c += 1
            break
    if c == 0:
        k += 1

print(m)
```

## Задание 2

```py
n = int(input())
a = list(map(int, input().split()))

p1 = 0
p2 = 0
p3 = 0
d = n

for i in range(n):
    if a[i] == 1:
        p1 = 1
    elif a[i] == 2:
        p2 = 1
    elif a[i] == 3:
        p3 = 1
    
    if p1 == 1 and p2 == 1 and p3 == 1:
        d = i + 1
        break

print(d)
```

## Задание 3

```py
from string import ascii_lowercase

s = input()
m = 0
c = ''

for sym in ascii_lowercase:
    k = s.count(sym)
    if k > m:
        m = k
        c = sym

print(s.replace(c, ''))
```

## Задание 4

```py
n = int(input())
r1 = "1234567890"
r2 = "qwertyuiop"
r3 = "asdfghjkl"
r4 = "zxcvbnm"

for i in range(n):
    s = input()
    k1 = 0
    k2 = 0
    k3 = 0
    k4 = 0
    for c in s:
        if c in r1:
            k1 = 1
        elif c in r2:
            k2 = 1
        elif c in r3:
            k3 = 1
        elif c in r4:
            k4 = 1
    if k1 == 1 and k2 == 1 and k3 == 1 and k4 == 1:
        print("strong")
    else:
        print("weak")
```

## Задание 5

```py
t = input()
n = int(input())
d = ["6", "7", "8", "9", "10", "Jack", "Queen", "King", "Ace"]
a = []

for i in range(n):
    r1, s1 = input().split()
    r2, s2 = input().split()
    if s2 == s1 and d.index(r2) > d.index(r1):
        a.append("1")
    elif s2 == t and s1 != t:
        a.append("1")
    else:
        a.append("0")

print(*a)
```