
'x=float(input("Enter the mass in kg: "))
velocity = float(input("Enter the velocity in m/s: "))
momentum= x*velocity
print("momentum is: ",momentum)
energy = x*(velocity**2)
print("energy is: ",energy)'''

import math
n=int(input("Entewr a number: "))
if 0<=n & n<10:
    print(f"Square of {n}:{n**2}")
elif 10<=n<100:
    print(f"Square root of {n}:{math.sqrt(n):.2f}")
elif 100<=n<1000:
    print(f"cube root of {n}:{n**(1/3):.2f}")
else:
    print("Please enter a number between 0 and 999.")

'''import math
n=int(input("Enter number :"))
digits=len(str(abs(n)))

if digits == 1:
    print("square is",n**2)
    
elif digits == 2:
    print("square root is",math.sqrt(n))
    
elif digits == 3:
    print("cube root is",math.cbrt(n))
    
else :
    print("Invalid number")'''

