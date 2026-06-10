# blood-group-age-color-tester
def check_voting_eligibility(age):
    return "Eligible to Vote" if age >= 18 else "Not Eligible to Vote"


def main():
    print("=" * 40)
    print("PERSON INFORMATION SYSTEM")
    print("=" * 40)

    name = input("Enter Name: ")
    blood_group = input("Enter Blood Group: ")
    bank_name = input("Enter Bank Name: ")
    account_number = input("Enter Account Number: ")
    age = int(input("Enter Age: "))
    favorite_color = input("Enter Favorite Color: ")

    print("\n" + "=" * 40)
    print("PERSON DETAILS")
    print("=" * 40)

    print(f"Name            : {name}")
    print(f"Blood Group     : {blood_group}")
    print(f"Bank Name       : {bank_name}")
    print(f"Account Number  : {account_number}")
    print(f"Age             : {age}")
    print(f"Favorite Color  : {favorite_color}")
    print(f"Voting Status   : {check_voting_eligibility(age)}")


if __name__ == "__main__":
    main()
