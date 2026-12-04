# Python Часть 5

## Задача 1

```py
n, m = map(int, input().split())
a = list(map(float, input().split()))

for step in range(m):
    b = []
    b.append((2 * a[0] + a[1]) / 3)
    
    for i in range(1, n - 1):
        b.append((a[i - 1] + a[i] + a[i + 1]) / 3)
        
    b.append((2 * a[n - 1] + a[n - 2]) / 3)
    a = b

for x in a:
    print(f"{x:.6f}", end=" ")
```

## Задача 2

```py
n = int(input())
a = list(map(int, input().split()))

a.sort(key=lambda x: abs(x) * 2 + (1 if x > 0 else 0))

for x in a:
    print(x, end=" ")
```

## Задача 3

```py
s = input()
n = int(input())

d = {}
for i in range(n):
    w1 = input()
    w2 = input()
    d[w1] = w2

for i in range(1, len(s)):
    p1 = s[:i]
    p2 = s[i:]
    if p1 in d and p2 in d:
        print(d[p1] + d[p2])
        break
```

## Задача 4

```py
n, m = map(int, input().split())
a = []

for i in range(n):
    row = list(map(int, input().split()))
    a.append(row)

for j in range(m):
    for i in range(n):
        print(a[i][j], end=" ")
    print()
```