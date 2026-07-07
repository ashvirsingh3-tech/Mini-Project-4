import re
class Account:
    def __init__(self, acc_no, name, balance):
        self.acc_no = acc_no
        self.name = name
        self.__balance = balance

    def get_balance(self):
        return self.__balance

    def deposit(self, amount):
        self.__balance += amount
        print("Amount Deposited Successfully.")

    def _set_balance(self, amount):
        self.__balance = amount

    def withdraw(self, amount):
        if amount <= self.__balance:
            self.__balance -= amount
            print("Withdrawal Successful.")
        else:
            print("Insufficient Balance.")

    def display(self):
        print("\n------ Account Details ------")
        print("Account Number :", self.acc_no)
        print("Account Holder :", self.name)
        print("Balance :", self.__balance)

class SavingsAccount(Account):
    def withdraw(self, amount):
        if self.get_balance() - amount >= 500:
            self._set_balance(self.get_balance() - amount)
            print("Withdrawal Successful from Savings Account.")
        else:
            print("Minimum balance of ₹500 must be maintained.")

class CurrentAccount(Account):
    def withdraw(self, amount):
        if amount <= self.get_balance():
            self._set_balance(self.get_balance() - amount)
            print("Withdrawal Successful from Current Account.")
        else:
            print("Insufficient Balance.")


def validate_account(acc_no):
    pattern = r"^\d{10}$"      
    return re.match(pattern, acc_no)

print("====== Bank Account System ======")

while True:
    acc_no = input("Enter 10-digit Account Number: ")

    if validate_account(acc_no):
        break
    else:
        print("Invalid Account Number! Enter Again.")

name = input("Enter Account Holder Name: ")
balance = float(input("Enter Initial Balance: "))

print("\nSelect Account Type")
print("1. Savings Account")
print("2. Current Account")

choice = input("Enter Choice: ")

if choice == "1":
    account = SavingsAccount(acc_no, name, balance)
elif choice == "2":
    account = CurrentAccount(acc_no, name, balance)
else:
    print("Invalid Choice! Defaulting to Savings Account.")
    account = SavingsAccount(acc_no, name, balance)

while True:
    print("\n====== MENU ======")
    print("1. Deposit")
    print("2. Withdraw")
    print("3. Check Balance")
    print("4. Display Account")
    print("5. Exit")

    option = input("Enter Your Choice: ")

    if option == "1":
        amount = float(input("Enter Deposit Amount: "))
        account.deposit(amount)

    elif option == "2":
        amount = float(input("Enter Withdrawal Amount: "))
        account.withdraw(amount)

    elif option == "3":
        print("Current Balance: ₹", account.get_balance())

    elif option == "4":
        account.display()

    elif option == "5":
        print("Thank You!")
        break

    else:
        print("Invalid Choice! Please Try Again.")
