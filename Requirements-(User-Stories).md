# 1.
The calculations must obey basic mathmatical rules. The user does a multiply opperation after a addition opperation, then the multiply should be calculated firstly. For eaxmple, 2+2×2 should show 6 instead of 8.

# 2.
If user continuously presses equal button after division, calculator will recursively do the same division to the dividend, and the new result is the new dividend where divisor keep same. This feature applies to all type of calculation.

# 3.
User can delet operations and operands in sequence by press delet button. The new result shoould be calculated automatically after deleting.

# 4.
Any operator, except parentheses, can be only enter once before the next number been entered, calculator will change to other operator if any other operating button has been pressed before the next number, except percentage button that allow operator after it.

# 5.
Press +/- button to enter negative sign, press again before enters number to remove the sign. If press it after entered a nuymber, it would give close brakcet.

# 6.
User can continuously enter open bracket, and the calculator will still do the correspoing calculation even if the number of open bracket did not match the close bracket. For example, (((1+2)×3 will show 9 and (((1+2×3 will show 7.

# 7.
For a single number, the percentage button will diveid that number by 100, for example 5% = 0.05. 

If there exist previous number and operations, the percentage button will divide the number in front it by 100 and multiply/divide the number in front of the number we have divided by 100, then finally apply the corresponding operation to the the number in front of the number we have divided by 100.
For eample, 5+50% will show 7.5, since we multiply 5 by 0.5 (50%) and plus 5 with 5*0.5.