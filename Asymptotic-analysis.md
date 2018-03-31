Analysis of loop:
### Case 1: loop variables is divided / multiplied by a constant amount
//here c represents constant value
for (int i = 1; i <=n; i=i*c) {
       
 }

 for (int i = n; i > 0; i=i/c) {
       
}
### Detailed time complexity analysis for loop variable i=i*c 
lets generate the values of i for some initial iteration:
1st : 1
2nd : 1*c
3rd : 1*c*c = c^2
4th :  .. = c^3
xth loop iteration where n gets exhausted:   c^(x-1) = n

now taking log of base c both side
 log(c^(x-1)) = logn
(x-1)logc = logn 
 (x-1)*1 = logn   [logc = 1, because base is c]
  x-1 = logn
  x=logn   [discard the constant 1]
Thus, loop will iterate logn times.





 

