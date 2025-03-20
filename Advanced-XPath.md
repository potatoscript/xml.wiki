# 🌟 Advanced XPath: Mastering the XML Galaxy 🚀

## 🧙‍♂️ The Quest of Alex 🧠 and Mia 🎓 to Conquer Advanced XPath 📚

After mastering the basics of **XPath**, Alex 🧠 and Mia 🎓 realized they needed more powerful techniques to **extract, filter, and manipulate** complex XML data. They wanted to become XPath **wizards** who could unlock even the most **hidden treasures** of large XML files. So, they set off on a quest to learn **Advanced XPath**! 🌟

---

## 📖 What is Advanced XPath? 🤔

**Advanced XPath** builds on the basic concepts by introducing more powerful expressions, **complex conditions**, and **functions** to refine searches and manipulate data effectively. With advanced XPath, Alex 🧠 and Mia 🎓 can:
- Apply **filters** to select specific elements.
- Use **wildcards** to match multiple elements.
- Leverage **axes** to navigate through complex document structures.
- Use **functions** to manipulate and extract data.

---

## 🗺️ XML Document for Our Adventure 📜

Let’s look at the XML document Alex 🧠 and Mia 🎓 are working with:

```xml
<bookstore>
    <book id="1" genre="fantasy">
        <title lang="en">Harry Potter</title>
        <author>J.K. Rowling</author>
        <price>29.99</price>
        <publisher country="UK">Bloomsbury</publisher>
    </book>
    <book id="2" genre="fantasy">
        <title lang="en">The Hobbit</title>
        <author>J.R.R. Tolkien</author>
        <price>19.99</price>
        <publisher country="UK">Allen & Unwin</publisher>
    </book>
    <book id="3" genre="science-fiction">
        <title lang="fr">Dune</title>
        <author>Frank Herbert</author>
        <price>24.50</price>
        <publisher country="US">Chilton Books</publisher>
    </book>
</bookstore>
```

---

## 🚀 1. Using Wildcards: The Magic Key 🗝️

Wildcards are used to **match multiple elements** or **attributes**. Wildcards help Alex 🧠 and Mia 🎓 when they are unsure of the exact names of the elements they’re looking for.

### 📚 Wildcard Examples:
- `*` → Matches **any element**.
- `@*` → Matches **any attribute**.

#### Example 1: Select All Elements Inside `<book>`
```xpath
/bookstore/book/*
```
✅ This returns:
- `<title>`, `<author>`, `<price>`, and `<publisher>` for each book.

#### Example 2: Select All Attributes of `<book>`
```xpath
/bookstore/book/@*
```
✅ This returns:
- `id` and `genre` attributes of each `<book>` element.

---

## 🧭 2. XPath Axes: Navigating the XML Galaxy 🌌

**XPath Axes** allow Alex 🧠 and Mia 🎓 to move **relative** to a selected node and explore other nodes. They can move **up, down, sideways**, and even visit sibling elements.

### 📚 Common XPath Axes:
| Axis Name        | Description                           |
|------------------|---------------------------------------|
| `child::`        | Selects all **children** of a node.   |
| `parent::`       | Selects the **parent** of a node.     |
| `ancestor::`     | Selects all **ancestors** (parent, grandparent, etc.) |
| `descendant::`   | Selects all **descendants** (children, grandchildren, etc.) |
| `following-sibling::` | Selects **siblings** after the current node. |
| `preceding-sibling::` | Selects **siblings** before the current node. |
| `attribute::`    | Selects attributes of the current node. |

---

### 🔥 Axis Examples:
#### Example 1: Select All Children of `<bookstore>`
```xpath
/child::bookstore/child::book
```
✅ Equivalent to `/bookstore/book`, returns all `<book>` elements.

#### Example 2: Select Parent of `<title>`
```xpath
//title/parent::book
```
✅ Returns the `<book>` elements containing the titles.

#### Example 3: Select All Siblings After `<title>`
```xpath
//title/following-sibling::author
```
✅ Returns the `<author>` elements after each `<title>`.

#### Example 4: Select Ancestors of `<title>`
```xpath
//title/ancestor::bookstore
```
✅ Returns the `<bookstore>` element.

---

## 🎯 3. Using Predicates for Advanced Filtering 🔍

**Predicates** `[ ]` allow Alex 🧠 and Mia 🎓 to apply conditions to refine their XPath queries.

### 🔥 Predicate Examples:
#### Example 1: Select Books with Genre `fantasy`
```xpath
/bookstore/book[@genre='fantasy']
```
✅ Returns:
- `<book>` elements for **Harry Potter** and **The Hobbit**.

#### Example 2: Select Titles of Books Priced Above 20
```xpath
/bookstore/book[price > 20]/title
```
✅ Returns:
- **Harry Potter** and **Dune**.

#### Example 3: Select the Second Book
```xpath
/bookstore/book[2]/title
```
✅ Returns:
- **The Hobbit**.

---

## 📚 4. XPath Functions: The Magic Wand 🪄

XPath provides **built-in functions** to manipulate and process XML data. These functions can be used to filter, count, and manipulate node sets.

### 🎯 Common XPath Functions:
| Function        | Description                            |
|-----------------|----------------------------------------|
| `text()`        | Returns the text content of a node.    |
| `contains()`    | Checks if a string contains a substring. |
| `starts-with()` | Checks if a string starts with a substring. |
| `ends-with()`   | Checks if a string ends with a substring. |
| `count()`       | Counts the number of nodes.            |
| `position()`    | Returns the position of the node.      |
| `last()`        | Selects the last node in a list.       |

---

### 📚 Function Examples:
#### Example 1: Get Titles Where the Title Contains "Harry"
```xpath
//title[contains(text(), 'Harry')]
```
✅ Returns:
- **Harry Potter**

#### Example 2: Count All Books
```xpath
count(/bookstore/book)
```
✅ Returns:
- `3` (the number of books).

#### Example 3: Select the Last Book
```xpath
/bookstore/book[last()]
```
✅ Returns:
- **Dune**

#### Example 4: Select Titles Where Price Starts with "2"
```xpath
/bookstore/book[starts-with(price, '2')]/title
```
✅ Returns:
- **Harry Potter**
- **Dune**

---

## 🕵️‍♂️ 5. Advanced Attribute Selection 🎯

Alex 🧠 and Mia 🎓 also learned how to use XPath to target elements based on **multiple attributes** and **complex conditions**.

### 📚 Examples:
#### Example 1: Select Books with `id=1` and Genre `fantasy`
```xpath
/bookstore/book[@id='1' and @genre='fantasy']
```
✅ Returns:
- The book **Harry Potter**.

#### Example 2: Select Publishers Located in the UK
```xpath
/bookstore/book/publisher[@country='UK']
```
✅ Returns:
- **Bloomsbury** and **Allen & Unwin**.

---

## 🎯 6. Combining Multiple Conditions with Logical Operators 🤝

XPath allows using logical operators to **combine multiple conditions**.

### 📚 Logical Operators:
- `and` → Both conditions must be **true**.
- `or` → At least one condition must be **true**.

#### Example 1: Select Books Priced Over 20 AND Written in English
```xpath
/bookstore/book[price > 20 and title/@lang='en']
```
✅ Returns:
- **Harry Potter**.

#### Example 2: Select Books with `genre='fantasy'` OR Price Less Than 20
```xpath
/bookstore/book[@genre='fantasy' or price < 20]
```
✅ Returns:
- **Harry Potter**
- **The Hobbit**

---

## 🎁 7. XPath Expressions to Explore Complex Data 🎩

Here are some **advanced XPath expressions** Alex 🧠 and Mia 🎓 mastered:

### 📚 Select All Books with Publisher Country `UK` and Price Greater Than 20
```xpath
/bookstore/book[publisher[@country='UK'] and price > 20]
```
✅ Returns:
- **Harry Potter**

### 📚 Select Authors Where the Title Ends with "er"
```xpath
/bookstore/book[ends-with(title, 'er')]/author
```
✅ Returns:
- **J.K. Rowling**

