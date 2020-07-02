a = [1, 2, 3]
a.append(4)
a

a.append([5,6])
a

a = [1, 4, 3, 2]
a.sort()
a

a = ['a', 'c', 'b']
a.reverse()
a

a = [1,2,3]
a.index(3)
a.index(1)

a.index(0)

a = [1, 2, 3]
a.insert(0,4)
a

a = [1, 2, 3, 1, 2, 3]
a.remove(3)
a.remove(3)
a.remove(2)
a

a = [1, 2, 3]
a.pop()
a

a = [1, 2, 3, 1]
a.count(1)

a = [1, 2, 3]
a.extend([4,5])
a
b = [6,7]
a.extend(b)
a

t1 = ()
t2 = (1,)
t3 = (1, 2, 3)
t4 = 1, 2, 3
t5 = ('a', 'b', ('ab', 'cd'))

t1 = (1, 2, 'a', 'b')
t1[0] = 'c'

t1 = (1,2,'a','b')
t1[0]
t1[3]

t1 = (1,2,'a','b')
t1[1:]

t2 = (3,4)
t1 + t2

dic = {'name' : 'pey', 'phone' : '0119993323', 'birth' : '1118'}
a = {'a' : [1,2,3]}
a

grade = {'pey' : 10, 'julliet' : 99}
grade['pey']

a = {1:'a', 2:'b'}
a[1]
a[2]

a = {[1,2] : 'hi'}

a = {'name' : 'pey', 'phone' : '0119993343', 'birth' : '1118'}
a.keys()

a.values()
a.items()
a.clear()
a.get('name')
a.get('phone')
'name' in a
'email' in a

s1 = set([1,2,3])
l1 = list(s1)
l1
l1[0]
t1 = tuple(s1)
t1
t1[0]

s1 = set([1, 2, 3, 4, 5, 6])
s2 = set([4, 5, 6, 7, 8, 9])
s1 & s2
s1.intersection(s2)
s1 | s2

s1 = set([1, 2, 3])
s1.add(4)
s1
s1.update([4, 5, 6])
s1
s1.remove(2)
s1

bool('python')
bool('')

a = 1
b = "python"
c = [1, 2, 3]

a = [1, 2, 3]
id(a)

a = [1, 2, 3]
b = a
a
id(a)
id(b)



a[1] = 4
a
b

a = 80
b = 75
c = 55

[a + b + c]

a = [881120-1068234]
yyyyddmm = a[:6]
num = a[8:16]
print(yyyyddmm)

pin = "881120-1068234"
print(pin[7])

a = "a:b:c:d"
b = a.replace(":", "")
b
a = [1,3,5,4,2]
a.sort()
a.reverse()
a

a = ['Life', 'is', 'too','short']
result = " ".join(a)
print(result)


a = (1,2,3)

a = (1, 2, 3)
a = a + (4,)
a

a = {'A' : 90, 'B' : 80, 'C' : 70}


a = b = [1, 2, 3]
a[1] = 4
print(b)

a = [1, 1, 1, 2, 2, 3, 3, 3, 4, 4, 5]
aSet = set(a)
b = list(aSet)
b

age = int(input("너 몇살이니?"))
if age < 19:
    print("애들은 가라")


porket = ['paaer', 'maney', 'cellphone']
if 'money' in pocket
    pass
else:
    print("카드를 꺼내라")



treeHit = 0

     treeHit = treeHit +1
     print("나무를 %d번 찍었습니다." % treeHit)
\    if treeHit == 10:
         print("나무 넘어갑니다.")


prompt = """
1. add  
2. Del
3. List
4. Quit
'''
enter number: """

 number = 0
 while number != 4:
     print(prompt)
     number = int(input())


1. Add
2. Del
3. List
4. Quit

Enter number:




















coffee = 10
money = 300
while money:
    print("돈을 받았으니 커피를 줍니다")
    coffee = coffee -1
    print("남은 커피의 양은 %d개 입니다." % coffee)
    if coffee == 0:
        print("커피가 다 떨어졌습니다. 판매를 중지합니다.")
        break


a = 0
while a < 10:
    a = a + 1
    if a % 2 == 0: continue
    print(a, end='')

1
3
5
7
9





while True:
    print("Ctrl+C를 눌러야 while문을 빠져나갈 수 있습니다.")


a = [(1,2), (3,4), (5,6)]
for (first, last) in a:
    print(first + last, end=' ')




marks = [90, 25, 67, 45, 80]

number = 0
for mark in marks:
    number = number +1
    if mark < 60:
        continue
    print("%d번 학생 축하합니다!." % number)
    

a = range(10)
a


add = 0
for i in range(1, 11):
    add += i
    add = add + i
print(add)


for i in range(2,10):
    for j in range(1,10):
        print(i, "x" , j , "=" , i*j, end=" ")
    print('')


a = [1, 2, 3, 4]
result = []
for num in a:
    result.append(num*3)


print (result)


a = [1, 2, 3, 4]
result = [num * 3 for num in a]
print(result)

i = 0
while True:
    i += 1
    if i > 5: break
    print('*' *i)

A = [70, 60, 55, 75, 95, 90, 80, 80, 85, 100]
total = 0

for score in A:
    total += score

average = total / len(A)
print(average)










a = 1
for a in range(1, 101):
    print(a,end=' ')

a = 1
while a <= 1000:
    if a % 3 == 0:
        result += i
    i += 1

print(result)





