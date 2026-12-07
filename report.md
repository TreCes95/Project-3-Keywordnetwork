# Report – Keyword Co-occurrence Network

## Goal
In this project I built a network from the keywords of academic articles to
find the main topics and how they connect.

## What I did
First, I loaded the CSV file into a pandas DataFrame, where each row is one
article with up to 12 keyword columns. Then I did only the cleaning that was
necessary: I kept the keyword columns, removed the null values (rows with no
keywords, such as month labels, and empty cells), and converted all keywords
to lowercase. I put the keywords of each article into a list, which left 49
articles.

Tokenization was not needed. The keywords were already separated into their
own columns, and many keywords have more than one word (for example,
"organizational behavior"). Splitting them into single words would change
their meaning.

For each article, I made every pair of keywords in both directions and counted
how many articles each pair shares. With these counts I built a symmetric
co-occurrence matrix of 248 x 248 unique keywords. Then I turned the matrix
into a network with **248 nodes (keywords) and 2,141 edges (connections)**.

For each keyword I calculated:
- **Degree**: the number of different keywords it connects to.
- **Strength**: the sum of all its connection weights.

## Challenges
- **Removing nulls.** At first I used `dropna(how='any')`, but it deleted a
  whole article if it had even one empty keyword cell. Most articles have fewer
  than 12 keywords, so I was losing real data. I changed it to
  `dropna(how='all')`, which only deletes rows where all keywords are empty.
  The articles still had some empty cells, so I removed those for each article
  when I made its keyword list.
- **Counting pairs in both directions.** My first loop only made pairs in one
  direction, (a, b). The task asks to count (a, b) and (b, a), so I changed the
  loop to use every position for both keywords and skip only the same position
  (`i != j`). Then I used `nltk.FreqDist` to count each pair.
- **Duplicate pairs in the top 10.** At the end, when I used `most_common(10)`
  to show the top 10 pairs, every pair appeared twice, for example (a, b) and
  (b, a), so I only had 5 different pairs. This happened because I counted
  both directions on purpose. To fix it, I kept only one copy of each pair:
  the one where the two keywords are in alphabetical order.

## Results
**1. The most important keyword is "organizational behavior."**
It appears with 166 different keywords (degree) and has 265 co-occurrences in
total (strength). The second keyword, "organizational effectiveness," is far
behind, with 104 and 144.

**2. Both rankings show the same top 10 keywords.**
Ranking by degree or by strength gives the same 10 keywords, only in a
slightly different order. They are all general management topics, such as
management science, personnel management, and decision making.

**3. The keywords that appear together most often:**
"organizational behavior" and "organizational effectiveness" appear together
in 11 articles, more than any other pair. In fact, 9 of the top 10 pairs
include "organizational behavior."

**4. More partners means more co-occurrences.**
In the scatter plot, the dots form an almost straight line: when degree goes
up, strength goes up too. Most keywords are in the bottom-left corner, which
means they have few partners. "Organizational behavior" is alone at the top
right, far from all the others.

## Conclusion
This project was very useful to put the theory into practice. It complemented
what we saw in Module 11 and in class, and it made the definitions of the
adjacency matrix, the weighted network, degree, and strength much clearer to
me. I also learned that clean, well-organized data is the base of a good
analysis: once the keywords were clean and organized by article, I could build
the matrix and the network, run the analysis, and see how each keyword
performs, for example why "organizational behavior" stands out as the most
connected keyword.
