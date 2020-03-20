<Here goes a description of the register machine code format, similar to Section 5.1.5 of SICP JS>

# Based on [SICP Instruction Summary 5.1.5](https://sicp.comp.nus.edu.sg/chapters/100):

This section is still work in progress.

## Treatment of register assignment:

### 1. Assigning a value from one register to another.

Assigning a value from register 'register-name-from' to 'register-name-to':

```js
assign(register-name-to, reg(register-name-from))
```

For example, if you assign contents from register D to register C:

```js
assign("C", reg("D"))
```

### 2. Assigning a value from one register to another.

Assigns a constant value to 'register-name'. Constant value is predefined.

```js
assign(register-name, constant(constant-value))
```

During the treatment of a self-evaluating expression, we can also treat the expression as a constant value.
Examples include:

Assignment of numeric values:

```js
assign("A", constant(100))
```

Assignment of booleans:

```js
assign("B", constant(true))
assign("C", constant(false))
```

#### Some noteworthy tips:

  - "register-name" seen in round brackets are just the actual register names in strings.

### 3. New instructions:

Even though [SICP Instruction Summary 5.1.5](https://sicp.comp.nus.edu.sg/chapters/100) is already listed some instructions, we will remention it here as some instrcution APIs are not consistent.

#### 3.1 Perfrom

Perform an operation: 

```js
perform(list(op(operation_name), inputs...))
```

#### 3.2 Test

Test an operation:

```js
test(list(op(operation_name), inputs...))
```

#### 3.3 Branch

make a branch with a label:

```js
branch(label(label_name))
```

#### 3.4 Go_to

Go to corresponding label_name value:

```js
go_to(label(label_name))
```

Go to corredponding register value:

```js
go_to(reg(register_name))
```

#### 3.5 save

Save the register value into stack:

```js
save(register_name)
```

#### 3.6 restore

Restore the value from stack to register:

```js
restore(register_name)
```

#### 3.7 vector_ref

Get the N<sub>th</sub> element of the vector:

```js
vector_ref(vector,n) 
```

#### 3.8 vector_set

Set the N<sub>th</sub> element of the vector with a value:

```js
vector_set(vector, n, value)
```
