# Project VICE — Mission 02: Logic Master

Individual submission for both mandatory parts of Mission 02.

## Part A — Logical Reasoning
See [Part-A-Logical-Reasoning.md](Part-A-Logical-Reasoning.md) for the answers and reasoning for all three puzzles.

## Part B — Data Structures & Algorithms
**Problem:** Longest Substring Without Repeating Characters  
**Language:** Java

### Approach: Sliding Window
Keep a window from `left` to `right` that contains no repeated characters. A hash map stores each character's most recent index. If the current character was previously seen inside the current window, move `left` to one position after that previous index. Update the maximum window length after each character.

### Complexity
- **Time:** O(n) average, because each character is processed once and hash-map operations are O(1) on average.
- **Space:** O(min(n, k)), where `k` is the number of distinct character values that may occur.

### Run
```bash
javac LongestSubstring.java
java LongestSubstring
```
Enter one line and press Enter. The program prints the length. An empty line prints `0`.

### Additional test cases
| Input | Expected output |
|---|---:|
| `abcabcbb` | 3 |
| `bbbbb` | 1 |
| `pwwkew` | 3 |
| `abcd` | 4 |
| `aab` | 2 |
| `dvdf` | 3 |
| empty string | 0 |
