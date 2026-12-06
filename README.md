# phone-number-and-email-address-extractor
Regex practice project-Program that can search text in your clipboard for phone numbers and email address w/ simple keyboard commands 

There is a boring task of finding every phone number and email address in a long web page or document.Manually scorlling would take a long time. This program fixes that by searching text in your clipboard for phone numbers and email addresses. Simply prssing 'CTRL+A' to select all the text then 'CTRL+C' to copy it to the clipboard, and then run the program. It can replace the text on the clipboard with just phone numbersand email adresses it finds. 

1. Outline/Plan
    1. Get text off clipboard 
    2. Find all phone numbers and emails address in the text
    3. Paste them on the clipboard 

    How things should work in the code:
        1. 'pyperclip' module to copy and paste strings
        2. create 2 regex:
            -matching the phone numbers 
            -matching the email addresses 
        3. find all matches , not just first match, of both regexes.
        4. neatly format matched strings into single string to paste
        5. Display some type of message if match not found.
        