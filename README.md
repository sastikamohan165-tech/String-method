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

26. You are given a list of numeric strings. Reverse the strings at odd indices of the list, and then add each reversed value to the string at the even index immediately before it. After adding, if the length of the resulting number is greater than 5, take the first 5 digits and store it in the corresponding index of a new output list.

Input: input_list = ["12345", "67890", "45678", "13579"]
Output: output_list = ["22221", "14320"]

input_list = ["12345", "67890", "45678", "13579"]

output_list = []

for i in range(0, len(input_list), 2):
    even = input_list[i]
    odd = input_list[i + 1][::-1]

    result = str(int(even) + int(odd))

    if len(result) > 5:
        result = result[:5]

    output_list.append(result)

print(output_list)

 

27. You are given a list of numeric strings. Multiply the strings at even indices by 2 and reverse the strings at odd indices. Then concatenate each pair (the even-indexed result followed by the odd-indexed result). If the resulting string is longer than 6 digits, keep only the last 6 digits in the output list.

Input: input_list = ["123", "456", "789", "321"]
Output: output_list = ["246654", "578123"]

input_list = ["123", "456", "789", "321"]
output_list = []
for i in range(0, len(input_list), 2):
    even = str(int(input_list[i]) * 2)
    odd = input_list[i + 1][::-1]
    result = even + odd
    if len(result) > 6:
        result = result[-6:]
    output_list.append(result)
print(output_list)

 

28. Given a list of strings, create a chain in which each subsequent string is derived from the previous string using these rules: if the previous string ends with a vowel, append its length to the current string; if it ends with a consonant, prepend the current string’s length to it; if it ends with a number, reverse the current string.

Input: arr = ["hello", "world", "code", "java"]
Output: result = ["hello", "world5", "edoc", "4java"]

arr = ["hello", "world", "code", "java"]
result = [arr[0]]
for i in range(1, len(arr)):
    previous = arr[i - 1]
    current = arr[i]
    if previous[-1].lower() in "aeiou":
        current = current + str(len(previous))
    elif previous[-1].isdigit():
        current = current[::-1]
    else:
        current = str(len(previous)) + current
    result.append(current)
print(result)

 

29. Given a list of daily temperatures, return a list such that, for each day in the input, it tells how many days you would have to wait until a warmer temperature. If there is no future day for which this is possible, put 0 instead.

Input: temperatures = [73, 74, 75, 71, 69, 72, 76, 73]
Output: result = [1, 1, 4, 2, 1, 1, 0, 0]

temperatures = [73, 74, 75, 71, 69, 72, 76, 73]
result = []
for i in range(len(temperatures)):
    count = 0
    for j in range(i + 1, len(temperatures)):
        if temperatures[j] > temperatures[i]:
            count = j - i
            break
    result.append(count)
print(result)

 
30. You are given a list of numeric strings. For strings at even indices (0, 2, 4, etc.), append the length of the string to itself. For strings at odd indices (1, 3, 5, etc.), prepend the length of the string to itself. If the resulting string exceeds 5 characters, take the first 5 characters and store it in a new output list.
Input: input_list = ["123", "4567", "890", "12345"]
Output: output_list = ["1233", "44567", "8903", "51234"]

input_list = ["123", "4567", "890", "12345"]
output_list = []
for i in range(len(input_list)):
    value = input_list[i]
    length = str(len(value))
    if i % 2 == 0:
        result = value + length
    else:
        result = length + value
    if len(result) > 5:
        result = result[:5]
    output_list.append(result)
print(output_list)


 
31. Given a string and a list of indices, replace the characters of the string at the given indices with a specified character.

Input: s = "hello"
indices = [1, 3]
replacement = "*"
Output: result = "h*l*o"

s = "hello"
indices = [1, 3]
replacement = "*"
result = list(s)
for i in indices:
    result[i] = replacement
result = "".join(result)
print(result)

 

32. Given two lists of strings, interleave them to form a single list. If one list is longer than the other, append the remaining elements of the longer list at the end.

Input: arr1 = ["a", "b", "c"]
arr2 = ["1", "2", "3", "4"]
Output: result = ["a", "1", "b", "2", "c", "3", "4"]

arr1 = ["a", "b", "c"]
arr2 = ["1", "2", "3", "4"]
result = []
n = max(len(arr1), len(arr2))
for i in range(n):
    if i < len(arr1):
        result.append(arr1[i])
    if i < len(arr2):
        result.append(arr2[i])
print(result)
