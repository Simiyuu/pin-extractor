# Pin Extractor 

A clever Python utility that extracts hidden numeric PIN codes from text, specifically formatted as poems.

##  Overview

The **Pin Extractor** function processes a list of multi-line strings (poems) and decodes a secret sequence of numbers from each one. It does this by analyzing the length of specific words based on their structural position within the text.

##  How It Works

For each poem provided in the list, the algorithm follows these rules:

1. **Line Separation:** Splits the poem into individual lines.
2. **Indexed Extraction:** Iterates through each line, tracking the line index (starting at index `0`).
3. **Word Targeting:** Splits each line into a list of words and targets the word that matches the current line index (e.g., the 0th word on the 0th line, the 1st word on the 1st line, the 2nd word on the 2nd line).
4. **Length Calculation:** Calculates the character length of that targeted word and appends it to the secret code.
5. **Fallback Mechanism:** If a line is too short and does not have enough words to match the current index, the script safely catches this and appends a `'0'` to the code, ensuring the program doesn't crash with an `IndexError`.

##  Usage

### Prerequisites

This script runs on standard **Python 3**. No external libraries or dependencies are required.

### Quick Start

Simply define your multi-line strings and pass them as a list to the `pin_extractor` function:

```python
# Define your poems
poem = """Stars and the moon
shine in the sky
white and
until the end of the night"""

poem2 = 'The grass is green\nhere and there\nhoping for rain\nbefore it turns yellow'

poem3 = 'There\nonce\nwas\na\ndragon'

# Extract the secret codes
secret_pins = pin_extractor([poem, poem2, poem3])

# View the results
print(secret_pins)
# Expected Output: ['5202', '3335', '54316']

```

## 📂 Code Structure

* `pin_extractor(poems)`: The core function accepting a list of strings and returning a list of extracted numeric strings.