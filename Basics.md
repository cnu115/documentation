Closures in JavaScript happen when a function “remembers” variables from its outer scope, even after that outer function has finished executing.

Here’s a simple closure example:

function outerFunction() {
  let count = 0; // variable in outer scope

  function innerFunction() {
    count++; // inner function still has access to 'count'
    console.log(count);
  }

  return innerFunction;
}

const counter = outerFunction(); // outerFunction executes and returns innerFunction

counter(); // 1
counter(); // 2
counter(); // 3

✅ Here’s what’s happening:
	•	outerFunction() runs and returns innerFunction.
	•	Normally, variables like count would be gone after outerFunction finishes.
	•	But because innerFunction closes over count, it keeps it alive in memory.
	•	Every call to counter() increments and remembers the updated count.

⸻

⚡ Another practical closure use case: creating private variables.

function createBankAccount(initialBalance) {
  let balance = initialBalance;

  return {
    deposit(amount) {
      balance += amount;
      console.log(`Deposited: ${amount}, Balance: ${balance}`);
    },
    withdraw(amount) {
      if (amount <= balance) {
        balance -= amount;
        console.log(`Withdrew: ${amount}, Balance: ${balance}`);
      } else {
        console.log("Insufficient funds!");
      }
    },
    getBalance() {
      return balance;
    }
  };
}

const account = createBankAccount(100);
account.deposit(50);   // Deposited: 50, Balance: 150
account.withdraw(30);  // Withdrew: 30, Balance: 120
console.log(account.getBalance()); // 120

Here, balance acts like a private variable that can’t be accessed directly from outside, only via the returned methods.

⸻

Do you want me to also show you a one-liner closure example (like in setTimeout) for quick interviews?