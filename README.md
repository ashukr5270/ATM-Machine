User Authentication Logic (authenticateUser method):-

* The purpose of this step is to verify the user's identity before granting access to banking features.

* Input Account Number: Prompts the user to "Enter your account number" and reads the input.

* Input PIN: Prompts the user to "Enter your PIN" and reads the input.

* Verification: Compares the entered account number against the hardcoded accountNumber ("123456") AND the entered PIN against the hardcoded pin ("1234").

Result:-

* IF both match: Displays "Authentication successful!" and returns true.

* ELSE: Displays "Invalid account number or PIN." and returns false.
