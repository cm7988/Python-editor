a = input("type anything: ")
b = input("and type again then im going to join them together and say it three times: ")
for number in range(3):
  print(a + b)

print()

c = int(399756 * 9)
print(c - 3)
d = int(482 * 9)
print(d - 3)
e = int(700813 * 9)
print(e - 3)

print()

f = input("username: ")
print(f + "@education.nsw.gov.au")

print()

password = input("guess the password to unlock the secret surprise: ")
if password == "secret123":
  print("SURPRISE!")
else:
  print("wrong password press save and run to try again")
