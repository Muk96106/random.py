# random.pi
import random

random.choice (["heads", "tails"])

import random

coin = random.choice(["heads", "tails"])
print(coin)

from random import choice

coin = choice(["heads", "tails"])
print(coin)

import random

number = random.randint(1, 10)
print(number)

import random

cards = ["jack", "queen", "king"]
random.shuffle(cards)
for card in cards:
    print(card)

import statistics

print(statistics.mean([100, 90]))

import sys

print("hello, my name is", sys.argv[1])

import sys

try:
    print("hello,my name is", sys.argv[1])
except IndexError:
    print("Too few arguments")

import sys

if len(sys.argv) < 2:
    print("Too few arguments")
elif len(sys.argv) > 2:
    print("Too many arguments")
else:
    print("hello, my name is", sys.argv[1])

import sys

# check for errors
if len(sys.argv) < 2:
    print("Too few arguments")
elif len(sys.argv) > 2:
    print("Too many arguments")

# print name tags
print("hello,my name is", sys.argv[1])

import sys
from unittest.mock import patch

def greet_user():
    if len(sys.argv) < 2:
        print("Too few arguments")
    elif len(sys.argv) > 2:
        print("Too many arguments")
    else:
        print("hello, my name is", sys.argv[1])

print("--- Testing with exactly one argument (valid) ---")
with patch.object(sys, 'argv', ['script_name.py', 'Alice']):
    greet_user()

print("\n--- Testing with too many arguments ---")
with patch.object(sys, 'argv', ['script_name.py', 'Alice', 'Bob']):
    greet_user()

print("\n--- Testing with too few arguments ---")
with patch.object(sys, 'argv', ['script_name.py']):
    greet_user()