Write a program
1) Get a number from keyboard;
2)Output the prime numbers between 1 and that number;

a.功能没问题，慢
def isPrime1(n):
    for i in range(2,n):
       if n%i == 0:
           return False
    return True

b.不需要测试从2到n -1 这个完整的范围里有没有n的因素，只需要测试从2到n的平方根这个范围就可以了。假设m是n的平方根，如果2到m之间没有n的因素，那么m到n - 1之间也必然没有n的因素。
def isPrime2(n):
    m = int(n**0.5) + 1
    for i in range(2,m):
        if n%i == 0:
            return False
    return True

c.只判断奇数，范围缩小一半
def if Prime3(n):
    if n%2 == 0:
        return False
    for i in range (3,int(n**0.5)+1,2):
        if n%i == 0:
            return False
    return True



