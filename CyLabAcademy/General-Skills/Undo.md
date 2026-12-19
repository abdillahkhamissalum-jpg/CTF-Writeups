# CTF Writeup: Undo

## Challenge Information

- **Platform:** CyLabAcademy (picoCTF)
- **Challenge:** Undo
- **Category:** General Skills
- **Difficulty:** Easy
- **Author:** Yahaya Meddy

## 1. Challenge Description

The challenge asked us to reverse a series of Linux text transformations to recover the original flag.

We were given a remote service to connect to using Netcat:

```bash
nc xebec.cylabacademy.net 40860
```

## 2. Solution

After connecting to the service, I was presented with five different transformations. Each step provided a transformed string and a hint explaining what had been done to the original flag.

### Step 1: Base64 Decoding

**Hint:** Base64 encoded the string.

I used:

```bash
base64 -d
```

The command decoded the Base64 string and reversed the first transformation.

### Step 2: Reversing the Text

**Hint:** Reversed the text.

I used:

```bash
rev
```

This command reverses the characters in a line, allowing me to recover the previous text.

### Step 3: Replacing Dashes with Underscores

**Hint:** Replaced underscores with dashes.

I used:

```bash
tr '-' '_'
```

The `tr` command translates characters. I used it to replace the dashes with underscores.

### Step 4: Restoring Curly Braces

**Hint:** Replaced curly braces with parentheses.

I used:

```bash
tr '()' '{}'
```

This replaced the opening and closing parentheses with their original curly braces.

### Step 5: Reversing ROT13

**Hint:** Applied ROT13 to letters.

I used:

```bash
tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

ROT13 shifts each letter by 13 positions. Applying the same transformation again reverses it and restores the original letters.

## 3. Final Flag

After successfully reversing all five transformations, I recovered the original flag:

```text
academy{Revers1ng_t3xt_Tr4nsf0rm@t10ns_050753f6}
```

## 4. What I Learned

- How to decode Base64 using Linux.
- How to reverse text using the `rev` command.
- How to replace characters using `tr`.
- How to reverse ROT13.
- How to approach Linux text-processing challenges step by step.

This challenge helped me understand how different Linux commands can be used to reverse text transformations and recover hidden information.

## 5. Tools Used

- Linux Terminal
- Netcat (`nc`)
- Base64
- `rev`
- `tr`
