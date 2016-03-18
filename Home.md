# loan_calculator wiki
#### Michael Juszkiewicz
#### March 17, 2016
This project was created to exercise general use cases of the C programming language. Pointers are used to pass variables by reference and structs are used to comprise a database of information useful to the user.  


```
Enter a name for account 0 (enter "done" to finish):
Account_one
Enter inital loan ammount for account 0 :
12000
Enter interest rate for account 0 :
4
Enter a name for account 1 (enter "done" to finish):
Account_two
Enter inital loan ammount for account 1 :
20000
Enter interest rate for account 1 :
6.5
Enter a name for account 2 (enter "done" to finish):
done



        Account Name        |Inital Ammount      |Interest Rate
        ---------------------------------------------------------------
        Account_one         |$           12000.00|                4.00%
        Account_two         |$           20000.00|                6.50%

Please enter your monthly contribution to Account_one:200
Total cost of Account_one : $      0.00

Please enter your monthly contribution to Account_two:200
Total cost of Account_two : $      0.00
Account             |Loan Ammount        |interest            |monthly payments    |number of payments  |Total Paid Back
-----------------------------------------------------------------------------------------------------------------------------
Account_one         |$           12000.00|               4.00%|$             200.00|                  67|$           13388.57
Account_two         |$           20000.00|               6.50%|$             200.00|                 144|$           28681.19`