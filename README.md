# BankAccount
class BankAccount:
  def __init__(self):
     self.balance=0
  print("welocome to the machine")
  def deposit(self):
      amount=float(input("Enter amount to be deposited"))
      self.balance+=amount
      print("\n Amount deposited:",amount)
  def withdraw(self):
      amount=float(input("Enter amount to be withdraw:"))
  if self.balance>=amount:
     self.balance-=amount
     print("\n you withdraw:",amount)
  else:
           print("\n Insufficient balance")
  def display(self):
       print("\n Net Available Balance=",self.balance)

#Driver code
s=BankAccount() #create an object of BankAccount
s.deposit()     #deposit money
s.withdraw()    #withdraw money
s.display()     #Display balance       
