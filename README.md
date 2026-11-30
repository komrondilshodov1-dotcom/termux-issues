# termux-issues
Issues for the Google Play build of Termux.

If you have installed Termux from Google Play, please report issues [here](https://github.com/termux-play-store/termux-issues/issues/new/choose) and nowhere else.
rates = {
    "USD": 9.50,
    "EUR": 10.30,
    "RUB": 0.105
}

def menu():
    os.system("clear")
    print("=" * 35)
    print("       SOMONI EXCHANGE")
    print("       Currency Calculator")
    print("=" * 35)
    print("1. Dollar (USD) to Somoni")
    print("2. Euro (EUR) to Somoni")
    print("3. Ruble (RUB) to Somoni")
    print("4. Change exchange rates")
    print("5. Exit")
    print("=" * 35)

while True:
    menu()
    choice = input("Choose: ")

    if choice in ["1", "2", "3"]:
        currency = {
            "1": "USD",
            "2": "EUR",
            "3": "RUB"
        }[choice]

        try:
            amount = float(input("Enter amount: "))
            if amount < 0:
                print("Amount cannot be negative!")
            else:
                result = amount * rates[currency]
                print("-" * 35)
                print(f"{amount:.2f} {currency}")
                print(f"= {result:.2f} TJS")
                print("-" * 35)
        except ValueError:
            print("Please enter a valid number!")

        input("\nPress Enter to continue...")

    elif choice == "4":
        currency = input("Currency (USD/EUR/RUB): ").upper()
        if currency in rates:
            try:
                new_rate = float(input("New rate: "))
                if new_rate > 0:
                    rates[currency] = new_rate
                    print("Rate updated!")
                else:
                    print("Rate must be positive!")
            except ValueError:
                print("Invalid rate!")
        else:
            print("Unknown currency!")
        input("\nPress Enter to continue...")

    elif choice == "5":
        print("Thank you for using SOMONI EXCHANGE!")
        break

    else:
        print("Wrong choice!")
        input("Press Enter...")
================================
       SOMONI EXCHANGE
     Currency Calculator
================================
1. Dollar (USD) to Somoni
2. Euro (EUR) to Somoni
3. Ruble (RUB) to Somoni
4. Change exchange rates
5. Exit
================================
Choose:Smm