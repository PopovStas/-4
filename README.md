print("Завдання 1")
a = float(input("Введіть перше число: "))
b = float(input("Введіть друге число: "))
c = float(input("Введіть третє число: "))

sum = a + b + c
dob = a * b * c
sub = max(a, b, c) - min(a, b, c)

print("Сума =", sum)
print("Добуток =", dob)
print("Різниця між найбільшим і найменшим =", sub)
print("-" * 40)

print("Завдання 2")
text = input("Введіть рядок: ")
new_text = text.replace(" ", "_")
print("Новий рядок:", new_text)
print("Кількість символів:", len(text))
print("-" * 40)

print("Завдання 3")
n = int(input("Введіть число: "))
if n % 2 == 0 and n > 50:
    print("Так")
else:
    print("Ні")
print("-" * 40)

print("Завдання 4")
N = int(input("Введіть число N: "))
print("Квадрати чисел до N, менші за 500:")
for i in range(1, N + 1):
    kvadrat = i ** 2
    if kvadrat < 500:
        print(kvadrat, end=" ")
print("\n" + "-" * 40)

print("Завдання 5")
count = 0
while True:
    num = float(input("Введіть число (0 — кінець): "))
    if num == 0:
        break
    if num > 0:
        count += 1
print("Кількість додатних чисел:", count)
