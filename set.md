Sets



Create a set:
my_set = {1, 2, 3, 4, 5}

Create set from list:
my_set = set ([1, 2, 3, 4, 5]) 

Create empty set:
empty_set = set()

Add element:
my_set.add(6)

Update set:
my_set.update([7, 8, 9])

Remove element:
my_set.remove(3)

Remove element if present:
my_set.discard(18)

Pop random element:
element = my_set.pop()

Clear set:
my_set.clear()

Copy set:
new_set = my_set.copy()

Shallow copy:
import copy; shallow_copy = copy.copy(my_set) 

Deep copy:
import copy; deep copy = copy.deepcopy (my_set)

Union of sets:
union_set = set1.union(set2)

Union using :
union_set = set1 | set2

Update set with union:
setl.update(set2)

Intersection of sets:
intersect_set = set1.intersection(set2)

Intersection using &:
intersect_set = set1 & set2

Update set with intersection:
set1.intersection_update(set2)

Difference of sets:
diff_set = set1.difference (set2)

Difference using -:
diff_set = set1 - set2

Update set with difference:
set1.difference_update (set2)

Symmetric difference:
sym_diff = set1.symmetric_difference (set2)

Symmetric difference using ^:
sym_diff = set1 ^ set2

Update set with symmetric difference:
set1.symmetric_difference_update(set2)

Check subset:
is_subset = set1.issubset(set2)

Check subset using <=:
is_subset = set1 <= set2

Check proper subset:
is_proper_subset = set1 < set2

Check superset:
is_superset = set1.issuperset (set2)

Check superset using:
is_superset = set1 >= set2

Check proper superset:
is_proper_superset = set1 > set2

Check disjoint sets:
is_disjoint = set1.isdisjoint(set2)

Frozen set (immutable):
frozen = frozenset ([1, 2, 3])

Set comprehension:
even_set = {x for x in range (10) if x%2==0}

Check if element in set:
is_present  =3 in my_set

Check if element not in set:
not_present = 10 not in my_set

Get length of set:
length = len(my_set)

Get max value:
max_val = max(my_set)

Get min value:
min_val = min(my_set)

Sum of set:
total = sum(my_set)