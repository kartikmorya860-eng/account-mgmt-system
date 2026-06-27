# Account Management System

A simple Python-based banking account management system that demonstrates object-oriented programming principles with core banking operations.

## 📋 Features

- **Debit Operations** - Withdraw money from your account
- **Credit Operations** - Deposit money into your account
- **Balance Inquiry** - Check your current account balance
- **Account Tracking** - Maintain account number and balance

## 🚀 Getting Started

### Prerequisites

- Python 3.x installed on your system

### Installation

1. Clone the repository:

```bash
git clone https://github.com/yourusername/account-management-system.git
cd account-management-system
```

2. Run the application:

```bash
python acc.py
```

## 📝 Usage

### Basic Example

```python
from acc import My_account

# Create a new account with initial balance and account number
my_account = My_account(bal=70000, acc=2866)

# Debit (withdraw) money
my_account.debit(30000)

# Credit (deposit) money
my_account.credit(70000)

# Check balance
current_balance = my_account.get_balance()
print(f"Current Balance: Rs. {current_balance}")
```

### Output

```
Rs. 30000 was debited from your account 2866****
Total balance is 40000
Rs. 70000 was credit from your account 2866****
Total balance = 110000
```

## 🏗️ Project Structure

```
account-management-system/
├── acc.py                 # Main account management class
└── README.md             # Project documentation
```

## 💡 How It Works

### My_account Class

**Attributes:**

- `balance` - Current account balance
- `account_number` - Unique account identifier

**Methods:**

- `debit(amount)` - Withdraw money from the account
- `credit(amount)` - Deposit money into the account
- `get_balance()` - Return current balance

## 📊 Example Transactions

```python
# Initialize with 70,000 Rs.
account = My_account(70000, 2866)

# Transaction 1: Withdraw 30,000 Rs.
account.debit(30000)  # Balance: 40,000 Rs.

# Transaction 2: Deposit 70,000 Rs.
account.credit(70000)  # Balance: 110,000 Rs.
```

## 🔒 Security Note

This is an educational project demonstrating basic OOP concepts. For production use, consider:

- Adding authentication and authorization
- Implementing transaction logging
- Adding data validation and error handling
- Using secure database storage
- Implementing encryption for sensitive data

## 🛠️ Future Enhancements

- [ ] Multi-account support
- [ ] Transaction history
- [ ] User authentication
- [ ] Interest calculation
- [ ] Transfer between accounts
- [ ] Database integration
- [ ] Web interface (Flask/Django)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the MIT License - see the LICENSE file for details.

## 👨‍💻 Author

**Your Name** - _Initial work_ - [GitHub Profile](https://github.com/yourusername)

## 📞 Support

For support, email support@example.com or open an issue on GitHub.

---

**Note:** Replace `yourusername` and `Your Name` with your actual GitHub username and name before publishing.
