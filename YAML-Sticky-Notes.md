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