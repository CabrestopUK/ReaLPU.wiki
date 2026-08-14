This header/cpp file contains the "account" and "workspace" classes that the rest of the project is built upon

***
## accountutils::account class
The account class contains the basic account type, a container for money and log values

### float getValue()
Gets the value of an account object

### std::vector<std::string> getLedger()
Gets a vector containing a "log" for all account exchanges

### void pushLedger(std::vector<std::string> ledger_input);
Overwrites the log of the account object with your own

### void editValue(float change);
Edits the value of the account by a float value (relative)

***

## accountutils::workspaces::workspaceclassic
A "workspace" to manage a group of the "account" classes

### bool getAccountStatus(std::string account_name);
Returns the status of an account's existence in the workspace: true or False

### float getAccountValue(std::string account_name);
Gets the value of an account in the workspace

### std::vector<std::string> getAccountLedger(std::string account_name);
Gets the ledger(log) of an account in the workspace

### std::vector<std::string> getAllAccountNames();
Get a vector of all account names in the workspace

### bool createAccount(std::string name);
Create a new account in the workspace

### bool removeAccount(std::string account_name);
Removes an account from the workspace

### bool payment(float amount, std::string account_name);
Makes a payment by an amount into an account in the workspace

### bool transfer(float amount, std::string account1, std::string account2);
Transfers an amount from one account to another in the workspace

### bool fileDump(std::string target_file);
Saves workspace to a file

### bool fileCollect(std::string target_file);
Loads workspace from a file