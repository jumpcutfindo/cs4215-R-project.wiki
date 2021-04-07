A program in our joRdan interpretation, defined Backus-Naur Form, is as follows:

![image](https://user-images.githubusercontent.com/28668883/113813452-82ce8200-97a2-11eb-888e-870af2cbf82d.png)

## Syntax things to take note
- Return functions are only allowed in the bodies of functions
- Break and next functions are only allowed in loop bodies
- Our parser technically requires semicolons to terminate expressions, though single expressions entered in the REPL will be able to be parsed correctly with only an error logged in the console.
- Strings accept unicode escape sequences, however, since we use JavaScript's underlying JSON parsing facilities joRdan strings must be surrounded by double quotes "".
- Various number formats are supported, including hexadecimal (0xAF) and scientific notation (1E-10)