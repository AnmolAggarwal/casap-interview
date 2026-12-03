# How to use

## Slides
1. [Open the slides](https://anmolaggarwal.github.io/casap-interview/).
2. Click **Present** and use the arrow buttons to navigate.

## Prototype
1. [Open the prototype](https://anmolaggarwal.github.io/casap-interview/prototype.html).
2. Use **Next Short** to browse two Shorts and reach the product video.
3. Tap **Buy in YouTube**, choose a color, and confirm the demo purchase.
4. Tap **X** or **Continue watching** to return to the Short.

Optional: open **Creator setup** to approve a product tag and preview it.

All purchases are simulated. No payment is collected.

**Algorithmic Exercise:**
Check if the array is empty, if the number is an integer, and if mod 2 == 0. Will cover all edge cases. 


    FUNCTION GetEvenNumbers(array):
        IF input is not an array:
            RETURN error: "Please provide an array"

        CREATE empty list called evenNumbers
    
        FOR EACH item in array:
            IF item is an integer AND divisible by 2:
                ADD item to evenNumbers
    
        RETURN evenNumbers
