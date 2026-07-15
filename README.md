# bill-splitter
# A beginner Python script that calculates a restaurant bill split among friends — demonstrating arithmetic operators, the += operator, and basic real-world math logic (totals, tips, and division).
running_total = 0

num_of_friends = int(input("Enter number of friends splitting the bill: "))

appetizers = float(input("Enter cost of appetizers: $"))
main_courses = float(input("Enter cost of main courses: $"))
desserts = float(input("Enter cost of desserts: $"))
drinks = float(input("Enter cost of drinks: $"))

running_total += appetizers + main_courses + desserts + drinks
print('Total bill so far:', running_total)

tip_percent = float(input("Enter tip percentage (e.g. 25 for 25%): "))
tip = running_total * (tip_percent / 100)
print('Tip amount:', tip)

running_total += tip
print('Total with tip:', running_total)

final_bill = running_total / num_of_friends
print('Bill per person:', round(final_bill, 2))
