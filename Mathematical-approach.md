Mathematical Algo tips:
### 1.  GCD and LCM
 * Factor: 
       example  12 :1,2,3,4,6,12 
  * **Fact about factors**:
 Factors always exist in pair.  We should pick element from leftmost and rightmost to form the pair.
        (1,12) =12, (2,6)=12 ,(3,4)=12
  
### How to find the GCD: Three ways are there:
     1.Through Prime Factorization
     2.Through Division (Divide larger with the smaller one, 
       and if Remainder is not zero then do the division between Divisor and Reminder.
     3.Through Subtraction

### Simplifying the fraction:
      12/30 = divide numerator and denominator with GCD to get the most simplified fraction.
      GCD of 12 and 30 is 6. If you divide 12/6 = 2, 30/6=5 so most simplified ratio for 12/30 = 2/5.


### 2. Unique property of power of 2(http://www.cut-the-knot.org/arithmetic/UnpropertyOfPowersOf2.shtml)  


Checking if a number is multiple of 2 or not
Fact:
* All power of two numbers have only one bit set e.g  16(10000).
* power-of-2  MINUS 1 has bits flipped. e.g 15 (01111).

So,  `if(n&(n-1)==0){`
      `//means power of 2`
     `}`

 

### 3. Consecutive numbers 
  Question : Which natural numbers can be written as the sum of two or more consecutive numbers ?   
 Answer :  A natural number greater than 1 can be written as sum of consecutive numbers except for power-of-2s.

   Let's see the counting : 1,2,3,4,5,6 and so on.  
   It means consecutive numbers always exist in even-odd pair.   
   Also,  sum of an odd and even number is always odd, so the sum of any consecutive pair is always odd.  
   Numbers can be represented as the sum of consecutive numbers. 
   But power of 2 cannot be represented as sum of consecutive numbers, because power of 2 cannot be composed using odd 
   even pair.
 

              

        
 

   
