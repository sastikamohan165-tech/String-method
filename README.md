# String-method
#remove all vowels and print the resultant string
a="Mysore"
b="aeiou"
for i in a:
    if i not in b:
        print(i,end="")

#sum is divisible by both 4 and 5;        
s = "abc"
sum = 0
for i in s:
    sum += ord(i)
print("Sum:", sum)
if sum % 4 == 0 and sum % 5 == 0:
    print("Divisible")
else:
    print("NA")
    
#reverse the string
a="Banglore"
print(a[::-1])

#palindrome        
a="java"
if a==a[::-1]:
    print("palindrome")
else:
    ("not palindrome")

#Count the number of vowels and consonants
a="Technology"
v=0
c=0
for i in a:
    if i in "aeiou":
        v += 1
    elif i != " ":
        c += 1
print(v)
print(c)

#non-repeating character
s = "developer"
for i in s:
    if s.count(i) == 1:
        break
print(i)

#Replace every occurrence
s = "Karnataka"
result = ""
for i in s:
    if i == 'a':
        result += '@'
    else:
        result += i
print(result)

#uppercase and reverse 
s = "learning"
s = s.upper()
print(s[::-1])

#check if two strings are anagrams
s1 = "listen"
s2 = "silent"
if sorted(s1) == sorted(s2):
    print("Anagram")
else:
    print("Not Anagram")

#Extract all digits from the string 
s = "abc123xyz456"
sum = 0
for i in s:
    if i >= '0' and i <= '9':
        sum += int(i)
print("Sum:", sum)

#
s = "management"
max_count = 0
result = ""
for i in s:
    count = 0
    for j in s:
        if i == j:
            count += 1
    if count > max_count:
        max_count = count
        result = i
print(result)

#remove all duplicate characters
s = "Mississippi"
result = ""
for i in s:
    if i not in result:
        result += i
print(result)

# Unique Characters
s = "Programming"
for i in s:
    if s.count(i) > 1:
        print("Not Unique")
        break
else:
    print("Unique")
    
# Extract Numbers and Sum
s = "hello123world456"
num = ""
total = 0
for i in s:    
    if i.isdigit():        
        num += i    
    else:        
        if num != "":           
            total += int(num) 
        num = ""
        if num != "":    
            total += int(num)
print(total)

# Reverse Words
s = "Hello World from Java"
words = s.split()
for i in range(len(words)-1, -1, -1):
    print(words[i], end=" ")
    
# Longest Substring
s = "abcabcbb"
result = ""
for i in s:
    if i not in result:
        result += i
    else:
        result = result[result.index(i)+1:] + i
print(len(result))

# Alphanumeric
s = "abcd1234"
if s.isalnum():
    print("Alphanumeric")
else:
    print("Not Alphanumeric")
    
# Replace Spaces
s = "open ai chat"
result = ""
for i in s:
    if i == " ":
        result += "_"
    else:
        result += i
print(result)

# Character Occurrence
s = "statistics"
for i in range(len(s)):
    count = 0
    for j in range(len(s)):
        if s[i] == s[j]:
            count += 1
    if s[i] not in s[:i]:
        print(s[i], ":", count)
        
# Toggle Case
s = "AbCdeF"
result = ""
for i in s:
    if i.isupper():
        result += i.lower()
    else:
        result += i.upper()
print(result)

# Smallest and Largest Substring
s = "welcometojava"
small = s[:3]
large = s[:3]
for i in range(len(s)-2):
    sub = s[i:i+3]
    if sub < small:
        small = sub
    if sub > large:
        large = sub
print("Smallest:", small)
print("Largest:", large)

# Vowel and Consonant
s = "Abcdef"
if s[0].lower() in "aeiou" and s[-1].lower() not in "aeiou":
    print("Yes")
else:
    print("No")
    
# Separate Letters and Numbers
s = "level12345"
letters = ""
numbers = ""
for i in s:
    if i.isalpha():
        letters += i
    else:
        numbers += i
print("Letters:", letters)
print("Numbers:", numbers)

# All Substrings
s = "abc"
for i in range(len(s)):
    for j in range(i+1, len(s)+1):
        print(s[i:j])
        
# ASCII Shift
s = "HelloWorld"
result = ""
for i in s:
    result += chr(ord(i) + 2)
print(result)
