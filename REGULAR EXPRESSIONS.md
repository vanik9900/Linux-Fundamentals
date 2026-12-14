REGEX EXPRESSIONS 

Regular expressions are patterns of text that you define to search documents and match exactly what you’re looking for.  
Regex is available in many programming languages and tools, such as grep or sed, making it a versatile and powerful tool in our toolkit.

**Character :**   
When we are going to search for a  string in a file or block of text,we can directly search it but what happens if we want to search for pattern or text?  For example, I am looking for a word that starts with a specific letter, or any words that end with numbers. That’s where Regular Expressions come in.

So, for searching a text like some word like cat,bat,fat : we could search for using square bracket \[\] : Ex : \[bcf\]at :   
Now we can use a \- dash to define ranges :   
Like : \[a-c\]zz will match azz, bzz, czz.

After that we can also combine ranges together :   
\[a-cx-z\]zz will match azz, bzz, czz, xzz, yzz, zzz.

If we want to use numbers too:  
file\[1-3\] will match file1, file2, file3

Now If we want to exclude characters from a charset with the ^ hat symbol, and include everything else.  
\[^k\]ing will match every char and symbol like : ring, sing, \$ing, but not king.

We can also exclude charsets, not just single characters.  
\[^a-c\]at will match every character like fat and hat, but not bat, cat.

**Note :** the charset \[abc\] will match the string abc, but also cba and ca. It does not match the string, but rather every occurrence of the specified characters in that string.

**WILDCARD :**   
The wildcard is used to match any single character is the (.) dot.That means that a.c will match aac, abc, a0c, a\!c and so on.  
Also , we can set a character as optional in your pattern using the ? mark. That means that abc? Will match ab and abc, since the c is optional.  
If we want to search for (.) a literal dot, you have to escape it with a \\\\ reverse slash. That means that a.c will match a.c, but also abc, a@c, and so on. But a\\.c will match just (a.c).  
EX : like if we want Cat, fat, hat, rat : so using **.at**

**Metacharacters and repetitions :** 

Now if we want to match bigger charsets. EX: \\d is used to match any single digit.   
\\d : matches a digit,like 9\.  
\\D: matches a non-digit,like A or @.  
\\w:matches an alphanumeric character,like a or 3\.  
\\W:matches a non-alphanumeric character,like \! or \#.  
\\s: matches a whitespace character(spaces, tabs, and line breaks).  
\\S: matches everything else (alphanumeric characters and symbols.).

Underscore ( \_ ) are included in the \\w metacharacter and not in \\W.

We want a pattern that matches many characters of a single type in a row, and we can do that with repetitions,for example, {2} is used to match the preceding character (or metacharacter, or charset) two times in row. Thatmeans that z{2} will match exactly **zz.**

EX : {12} exactly 12 times.

{1, 5} : 1 to 5 times. {2,}L 2 or more times,  \* : o or more times. , \+ : 1 or more times.

SomeTimes we want to search by a certain pattern in the beginning or the end of a line. We do that with these characters :   
^ \- starts with  
\$ \- ends with  
EX : if we want to search for a line that starts with abc, you can use **^abc** .  
	If  we want to search for a line that ends with xyz, you can use **xyz\$** .  
