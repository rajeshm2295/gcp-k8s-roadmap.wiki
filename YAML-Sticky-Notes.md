📝 YAML Sticky Notes

A quick-reference cheat sheet for YAML syntax used in Kubernetes and Ansible.

1. Key: Value (Basic Pair)

Always put a space after the colon (:).
yaml
Name: Server1
Use code with caution.

2. Dictionary / Map (Grouped Properties)

• Indent (2 spaces) = belongs inside the key above it.
• Items at the same level must use the exact same spaces (never use Tab, or YAML will throw a syntax error).
yaml
Mango:
  Calories: 105
  Fat: 0.4 g
Use code with caution.

3. List / Array (Multiple Items)

• -  (dash + space) = one item in a list.
yaml
Fruits:
  - Orange
  - Apple
  - Mango
Use code with caution.

4. List of Dictionaries (Objects in a List)

• -  starts each new object; indent its properties underneath.
yaml
Fruits:
  - Banana:
      Calories: 105
      Fat: 0.4 g
  - Grape:
      Calories: 62
      Fat: 0.1 g
Use code with caution.

⚡ 3-Second Golden Rule

• :  → Key & Value
• -  → List item
• Spaces → Inside the parent key above



📝 YAML Sticky Notes — Part 2

Quick cheat sheet covering nested structures, ordering rules, and comments.

1. Dictionary in Dictionary (Nested Properties)

• When a key holds multiple sub-properties, indent them underneath.
yaml
Color: Blue
Model:
  Name: Corvette
  Year: 1995
Transmission: Manual
Price: $20,000
Use code with caution.

2. List of Strings (Simple Array)

• Use -  to list multiple single values of the same type.
yaml
- Blue Corvette
- Grey Corvette
- Red Corvette
Use code with caution.

3. List of Dictionaries (Multiple Objects with Details)

• -  starts each new item; indent its properties to match.
yaml
- Color: Blue
  Model:
    Name: Corvette
    Year: 1995
  Transmission: Manual
  Price: $20,000
- Color: Grey
  Model:
    Name: Corvette
    Year: 1995
  Transmission: Manual
  Price: $22,000
Use code with caution.

4. Order Matters? (Dictionary vs. List)

• Dictionary = Unordered (Changing key order does not change the data).yaml
# Both are EQUAL (=)
Banana:            Banana:
  Calories: 105      Calories: 105
  Fat: 0.4 g         Carbs: 27 g
  Carbs: 27 g        Fat: 0.4 g
Use code with caution.
• List = Ordered (Changing item order makes it different).yaml
# These are NOT equal (≠)
Fruits:            Fruits:
  - Orange           - Orange
  - Apple            - Banana
  - Banana           - Apple
Use code with caution.

5. Comments (#)

• Start a line with # to add notes (ignored by YAML).
yaml
# List of Fruits
Fruits:
  - Orange
  - Apple
Use code with caution.