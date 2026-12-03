#Filip Rotim,

import random

# Pick a random number between 1 and 10
secret_number = random.randint(1, 10)
guess = None

print("I'm thinking of a number between 1 and 10.")

# Keep asking until the user guesses correctly
while guess != secret_number:
  guess = int(input("Take a guess: "))

  if guess < secret_number:
    print("Too low! Try again.")
  elif guess > secret_number:
    print("Too high! Try again.")
  else:
    print(f"You got it! The number was {secret_number}.")
