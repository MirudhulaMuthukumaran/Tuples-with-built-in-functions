num=(20,40,60,80,100,80,120)
print("Original Tuple: ",num)
print("First element: ",num[0])
print("Last Element: ",num[-1])
print("Tuple slice(index 1 to 4): ",num[1:5])
print("Count of 80: ",num.count(80))
print("Index of 40: ",num.index(40))
print("Length of Tuple: ",len(num))
print("Maximum Value: ",max(num))
print("Minimum Value: ", min(num))
print("Sum of elements: ",sum(num))
new_tup=num+(10,30)
print("After concatenation: ",new_tup)
rep_tup=num*2
print("Repeated tuple: ",rep_tup)


OUTPUT:
Original Tuple:  (20, 40, 60, 80, 100, 80, 120)
First element:  20
Last Element:  120
Tuple slice(index 1 to 4):  (40, 60, 80, 100)
Count of 80:  2
Index of 40:  1
Length of Tuple:  7
Maximum Value:  120
Minimum Value:  20
Sum of elements:  500
After concatenation:  (20, 40, 60, 80, 100, 80, 120, 10, 30)
Repeated tuple:  (20, 40, 60, 80, 100, 80, 120, 20, 40, 60, 80, 100, 80, 120)

