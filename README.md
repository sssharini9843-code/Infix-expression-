
def precedence(op):
if op in ('+', '-'): return 1
if op in ('*', '/'): return 2
return 0

def apply_op(a, b, op):
if op == '+': return a + b
if op == '-': return a - b
if op == '*': return a * b
if op == '/': return a / b  # Use // for integer division

def evaluate_infix(expression):
values = []  # Operand stack
ops = []     # Operator stack
i = 0

while i < len(expression):
char = expression[i]
if char == ' ':
i += 1
continue

# 1. If it's a number, parse and push to operand stack
if char.isdigit():
val = 0
while i < len(expression) and expression[i].isdigit():
val = (val * 10) + int(expression[i])
i += 1
values.append(val)
continue

# 2. If it's an opening parenthesis, push to operator stack
elif char == '(':
ops.append(char)

# 3. If it's a closing parenthesis, solve until '(' is found
elif char == ')':
while ops and ops[-1] != '(':
val2 = values.pop()
val1 = values.pop()
op = ops.pop()
values.append(apply_op(val1, val2, op))
ops.pop() # Remove '('

# 4. If it's an operator
else:
while ops and precedence(ops[-1]) >= precedence(char):
val2 = values.pop()
val1 = values.pop()
op = ops.pop()
values.append(apply_op(val1, val2, op))
ops.append(char)
i += 1

# 5. Process remaining operators
while ops:
val2 = values.pop()
val1 = values.pop()
op = ops.pop()
values.append(apply_op(val1, val2, op))

return values[0]

# --- Test ---
expression = "10 + 2 * (6 / 3)"
print(f"Expression: {expression}")
print(f"Result: {evaluate_infix(expression)}" 



Output:
Expression: 10 + 2 * (6 / 3)
Result: 14.0
