Tuple


Create a tuple:
my_tuple = (1, 2, 3, 4, 5)

Create tuple from list:
my_tuple = tuple([1, 2, 3, 4, 5])

Create tuple with single element:
single_tuple = (42,)

Create empty tuple:
empty_tuple = ()

Access tuple element:
element = my_tuple[0]

Negative indexing:
last = my_tuple[-1]

Slicing:
sub_tuple = my_tuple[1:4]

Concatenate tuples:
new_tuple = my_tuple + (6, 7, 8)

Repeat tuple:
repeated = my_tuple 3

Unpack tuple:
a, b, c = (1, 2, 3)

Unpack with *:
a, *rest = (1, 2, 3, 4, 5)

Swap values:
a, b = b, a

Nested tuples:
nested= ((1, 2), (3, 4))

Count occurrences:
count = my_tuple.count(2)

Index of element:
index = my_tuple.index(3)

Check if item exists:
exists = 3 in my_tuple

Check if item not exists:
not_exists = 18 not in my tuple

Get length of tuple:
length = len(my_tuple)

Get max value:
max_val = max(my_tuple)

Get min value:
min_val = min(my_tuple)

Sum of tuple:
total = sum(my_tuple)

Sort tuple (returns list):
sorted_tuple = sorted(my_tuple)

Sort tuple descending:
sorted_desc = sorted(my_tuple, reverse=True)

Convert list to tuple:
tuple_from_list = tuple([1, 2, 3])

Convert string to tuple:
tuple_from_string = tuple("Hello")

Zip tuples:
zipped = tuple(zip((1, 2, 3), ('a', 'b', 'c')))

Enumerate tuple:
for index, value in enumerate (my_tuple):

Filter tuple:
filtered = tuple(filter (lambda x: x% 2==0, my_tuple))

Map function to tuple:
mapped = tuple (map(lambda x: x*2, my tuple))

Any true in tuple:
any_true = any(my_tuple)

All true in tuple:
all_true = all(my_tuple)