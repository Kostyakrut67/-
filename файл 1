korzina = []

def dobavlenie():
    pizza = input("Какую пиццу добавить? ")
    korzina.append(pizza)
    print("Пицца добавлена!")

while True:
    print("\nДОБРО ПОЖАЛОВАТЬ")
    print("\n1. Пепперони")
    print("2. Маргарита")
    print("3. 4 сыра")
    print("4. Гавайская")
    print("5. Посмотреть корзину")
    print("6. Удалить пиццу")
    print("7. Выход")


    choice = input("Выбери действие: ")

    if choice == "1":
        korzina.append("Пепперони")
    elif choice == "2":
        korzina.append("Маргарита")
    elif choice == "3":
        korzina.append("4 сыра")
    elif choice == "4":
        korzina.append("Гавайская")
    elif choice == "5":
        print(korzina)
    elif choice == "6":
        nomer = input("Какую пиццу удалить? ")
        if nomer in korzina:
            korzina.remove(nomer)
            print("Удалено!")
        else:
            print("Такой пиццы нет")
    elif choice == "7":
        break
    else:
        print("Неверный выбор")
