#Filip Rotim, Ngoc Son trinh

import random

# Pick a random number between 1 and 10
secret_number = random.randint(1, 10)
guess = None

print("I'm thinking of a number between 1 and 10.")

# Keep asking until the user guesses correctly
while guess != secret_number:
  guess = int(input("Take a guess: "))
  except ValueError:
      print("Please enter a valid number.")
      continue
  if guess < 1 or guess > 10:
     print("Out of range! Please pick a number between 1 and 10.")
     continue
  attempts += 1

  if guess < secret_number:
    print("Too low! Try again.")
  elif guess > secret_number:
    print("Too high! Try again.")
  else:
    print(f"You got it! The number was {secret_number}.")
