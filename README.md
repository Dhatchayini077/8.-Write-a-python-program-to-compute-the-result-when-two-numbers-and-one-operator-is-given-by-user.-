# 8.-Write-a-python-program-to-compute-the-result-when-two-numbers-and-one-operator-is-given-by-user.-

a=int(input("enter 1st number is :"))
b=int(input("enter 2nd number :"))
c=input("enter the operation +,-,/,*:")
print("the result is : ",end='')
if c=='+':
    print(a+b)
elif c=='-':
    print(a-b)
elif c=='/':
    print(a/b)
elif c=='*':
    print(a*b)
else:
    print("eoor: wrog operator entered")

Output:

enter 1st number is :29
enter 2nd number :50
enter the operation +,-,/,*:+
the result is : 79

