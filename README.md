SWYNEX – VLSI Design Internship

Task 1: Specify Logic

Project: Simulated Digital Controller
Organization: SWYNEX Technologies

1. Project Objective

To specify and validate the Boolean logic of a simulated digital controller using the supplied practice dataset.

2. Input and Output Description

Signal| Description
R| Reset (active HIGH)
E| Enable
A| Input A
B| Input B
Y| Output

3. Boolean Expression

[
Y = \overline{R} \cdot E \cdot A \cdot B
]

The output becomes 1 only when Reset = 0, Enable = 1, Input A = 1 and Input B = 1.

4. Logic Operation

- Reset = 1: Output is 0.
- Reset = 0 and Enable = 0: Output is 0.
- Reset = 0, Enable = 1, A = 1 and B = 1: Output is 1.
- All other valid binary combinations produce 0.

5. Truth Table

Reset| Enable| A| B| Y
0| 0| 0| 0| 0
0| 0| 0| 1| 0
0| 0| 1| 0| 0
0| 0| 1| 1| 0
0| 1| 0| 0| 0
0| 1| 0| 1| 0
0| 1| 1| 0| 0
0| 1| 1| 1| 1
1| 0| 0| 0| 0
1| 0| 0| 1| 0
1| 0| 1| 0| 0
1| 0| 1| 1| 0
1| 1| 0| 0| 0
1| 1| 0| 1| 0
1| 1| 1| 0| 0
1| 1| 1| 1| 0

6. Assumptions

1. Reset is assumed to be active HIGH.
2. Reset forces the output to zero.
3. Inputs are assumed to be sampled at the rising edge of the clock.
4. Clock frequency is not specified in the supplied practice dataset.
5. Asynchronous reset behavior has not been independently tested.

7. Validation

Test| Expected| Observed| Status
Normal input| 1| 1| PASS
Missing input| REJECT| REJECT| PASS
Invalid binary input| REJECT| REJECT| PASS

8. Validation Rules

- All required inputs must be present.
- Binary inputs must contain only 0 or 1.
- Missing inputs are rejected.
- Invalid binary values are rejected.

9. Tools Used

- Android smartphone
- Google Sheets
- Google Drive
- GitHub

10. Limitations

- The supplied practice dataset contains 16 synthetic test records.
- Additional validation examples are synthetic.
- Physical hardware implementation was not performed.
- Clock timing and asynchronous reset behavior were not experimentally verified.

11. Conclusion

The simulated digital controller logic was specified using a Boolean expression and a 16-case truth table. Three validation scenarios were tested, and the observed results matched the expected results.

Project: SWYNEX VLSI Design Internship – Task 1
Status: Logic specification and basic validation completed.
