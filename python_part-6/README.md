# Python часть 6

## Задача 1

```py
n = int(input())
a = list(map(int, input().split()))
c = 0

for k in range(n):
    if a[k] >= 270:
        print("Crash", k + 1)
        c = 1
        break

if c == 0:
    print("No crash")
```

Вывод:

![alt text](image.png)

## Задача 2

```py
n = int(input())
a = []
b = []

for i in range(n):
    a.append(input())

for i in range(1, n - 1):
    if a[i - 1] == a[i + 1]:
        b.append(i + 1)

if len(b) > 0:
    print(*b)
else:
    print(-1)
```

Вывод:

![alt text](image-1.png)

## Задача 3

```py
n = int(input())
a = list(map(int, input().split()))
b = []

m = a[0]
c = 1
b.append(m)
b.append(c)

for i in range(1, n):
    if a[i] > m:
        m = a[i]
        c = 1
    elif a[i] == m:
        c += 1
    b.append(m)
    b.append(c)

print(*b)
```

Вывод:

![alt text](image-2.png)

## Задача 4

```py
n = int(input())
a = list(map(int, input().split()))
b = []

i = 1
while i != 0:
    b.append(i)
    i = a[i - 1]

for j in range(len(b) - 2, -1, -1):
    b.append(b[j])

print(*b)
```

Вывод:

![alt text](image-3.png)

## Задача 5

```py
a = []
for i in range(8):
    a.append(input())

w = 0
b = 0

for i in range(8):
    for j in range(8):
        if a[i][j] == 'w':
            if a[i - 1][j] == '.':
                w += 1
                if i == 6 and a[i - 2][j] == '.':
                    w += 1
            if j > 0 and a[i - 1][j - 1] == 'b':
                w += 1
            if j < 7 and a[i - 1][j + 1] == 'b':
                w += 1
        elif a[i][j] == 'b':
            if a[i + 1][j] == '.':
                b += 1
                if i == 1 and a[i + 2][j] == '.':
                    b += 1
            if j > 0 and a[i + 1][j - 1] == 'w':
                b += 1
            if j < 7 and a[i + 1][j + 1] == 'w':
                b += 1

print(w, b)
```