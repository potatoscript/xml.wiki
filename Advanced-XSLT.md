# 🚀 Advanced XSLT: Unlocking the Secrets of XML Transformation! 🧙‍♂️📚

## 🎓 The Next Challenge for Mia 🎓 and Alex 🧠

Mia 🎓 and Alex 🧠 had mastered the **basics of XSLT** and were transforming XML into HTML and other formats. But now, they were ready to level up! They wanted to **filter, sort, group, and manipulate data dynamically**, creating **complex and powerful transformations**! 🌟

To become true **XSLT masters**, they embarked on a journey to explore the **Advanced World of XSLT**! 🎯

---

## 🧠 What is Advanced XSLT? 🤔

**Advanced XSLT** goes beyond simple transformations by introducing:
- 🧩 **Sorting and Grouping** for organized output.
- 🔄 **Recursive Templates** to process nested or hierarchical data.
- 🧠 **Parameterization** for dynamic control over transformations.
- ⚡ **Multiple Output Formats** for different target outputs.
- 📝 **Advanced Functions and Extensions** to enhance XML processing.

---

## 📜 XML Data for the Adventure

Mia 🎓 and Alex 🧠 continued their journey with the following XML document:

```xml
<bookstore>
    <book id="1" genre="fantasy" year="1997">
        <title>Harry Potter</title>
        <author>J.K. Rowling</author>
        <price currency="USD">29.99</price>
        <publisher country="UK">Bloomsbury</publisher>
    </book>
    <book id="2" genre="fantasy" year="1937">
        <title>The Hobbit</title>
        <author>J.R.R. Tolkien</author>
        <price currency="USD">19.99</price>
        <publisher country="UK">Allen & Unwin</publisher>
    </book>
    <book id="3" genre="science-fiction" year="1965">
        <title>Dune</title>
        <author>Frank Herbert</author>
        <price currency="USD">24.50</price>
        <publisher country="US">Chilton Books</publisher>
    </book>
    <book id="4" genre="fantasy" year="1954">
        <title>The Lord of the Rings</title>
        <author>J.R.R. Tolkien</author>
        <price currency="USD">39.99</price>
        <publisher country="UK">George Allen & Unwin</publisher>
    </book>
</bookstore>
```

---

## 🎨 1. Sorting Data: `xsl:sort` 🔄

Mia 🎓 and Alex 🧠 wanted to **sort books by price** or **publication year** to create a neat list.

### 🎯 Using `xsl:sort` to Sort by Price
```xml
<xsl:for-each select="bookstore/book">
    <xsl:sort select="price" data-type="number" order="ascending" />
    <li>
        <strong>Title:</strong> <xsl:value-of select="title" /><br />
        <strong>Price:</strong> $<xsl:value-of select="price" />
    </li>
</xsl:for-each>
```

✅ **Explanation:**
- `xsl:sort` sorts books based on the `<price>` element.
- `data-type="number"` ensures numeric sorting.
- `order="ascending"` sorts prices from lowest to highest.

---

### 🎯 Sorting by Year (Descending)
```xml
<xsl:for-each select="bookstore/book">
    <xsl:sort select="@year" data-type="number" order="descending" />
    <li>
        <strong>Title:</strong> <xsl:value-of select="title" /> (Published in <xsl:value-of select="@year" />)
    </li>
</xsl:for-each>
```

✅ **Explanation:**
- `@year` refers to the `year` attribute of the book.
- `order="descending"` sorts books from newest to oldest.

---

## 🧩 2. Grouping Data: `xsl:for-each-group` 🎭

Mia 🎓 and Alex 🧠 wanted to **group books by genre** and display them in organized sections.

### 🎯 Grouping by Genre
```xml
<xsl:for-each-group select="bookstore/book" group-by="@genre">
    <h2>Genre: <xsl:value-of select="current-grouping-key()" /></h2>
    <ul>
        <xsl:for-each select="current-group()">
            <li>
                <strong>Title:</strong> <xsl:value-of select="title" /> by <xsl:value-of select="author" />
            </li>
        </xsl:for-each>
    </ul>
</xsl:for-each-group>
```

✅ **Explanation:**
- `xsl:for-each-group` groups books based on the `@genre` attribute.
- `current-grouping-key()` returns the current group name (e.g., `fantasy` or `science-fiction`).
- `current-group()` processes all books in the current group.

---

## 🔁 3. Recursive Templates: Handling Nested XML 🌌

Mia 🎓 and Alex 🧠 encountered deeply **nested XML structures** and needed to process them **recursively**.

### 📚 Nested XML Structure:
```xml
<categories>
    <category name="Fiction">
        <category name="Fantasy">
            <book>The Hobbit</book>
            <book>Harry Potter</book>
        </category>
        <category name="Science Fiction">
            <book>Dune</book>
        </category>
    </category>
    <category name="Non-Fiction">
        <category name="Biography">
            <book>Steve Jobs</book>
        </category>
    </category>
</categories>
```

---

### 🎯 Recursive Template to Process Nested Categories
```xml
<xsl:template match="category">
    <ul>
        <li>
            <strong>Category:</strong> <xsl:value-of select="@name" />
            <xsl:apply-templates select="category" />
        </li>
    </ul>
</xsl:template>

<xsl:template match="book">
    <li>
        <strong>Book:</strong> <xsl:value-of select="." />
    </li>
</xsl:template>
```

✅ **Explanation:**
- `xsl:apply-templates` recursively processes nested `<category>` elements.
- `<book>` elements are handled separately by the second template.

---

## 🎁 4. Using Parameters and Variables: `xsl:param` and `xsl:variable` 🧠

Mia 🎓 and Alex 🧠 learned to use **parameters and variables** to make their transformations dynamic and flexible.

---

### 🎯 Using `xsl:param` for Dynamic Input
```xml
<xsl:param name="currency" select="'USD'" />
<xsl:template match="book">
    <li>
        <xsl:value-of select="title" />
        (<xsl:value-of select="price" /> <xsl:value-of select="$currency" />)
    </li>
</xsl:template>
```

✅ **Explanation:**
- `xsl:param` defines a parameter named `$currency` with a default value of `USD`.
- The value of `$currency` can be overridden dynamically when calling the XSLT.

---

### 🎯 Using `xsl:variable` to Store Values
```xml
<xsl:variable name="expensiveBooks" select="bookstore/book[price > 30]" />
<xsl:for-each select="$expensiveBooks">
    <li>
        <strong>Expensive Book:</strong> <xsl:value-of select="title" />
    </li>
</xsl:for-each>
```

✅ **Explanation:**
- `xsl:variable` stores a list of books where the price exceeds 30.
- The result is used for looping and displaying expensive books.

---

## 📚 5. Multiple Output Formats: `xsl:output` 📄

Mia 🎓 and Alex 🧠 discovered they could create **different output formats** from a single XSLT.

---

### 🎯 Define Multiple Outputs
```xml
<xsl:output method="html" indent="yes" />
<xsl:output method="text" />
<xsl:output method="xml" />
```

✅ **Explanation:**
- `method="html"` generates an HTML document.
- `method="text"` produces plain text.
- `method="xml"` generates a new XML document.

---

## ⚡ 6. Using `xsl:key` and `xsl:apply-templates` for Lookup and Filtering 🗝️

Mia 🎓 and Alex 🧠 learned to create **lookup keys** to filter or map data efficiently.

---

### 🎯 Define Key and Apply Templates
```xml
<xsl:key name="bookByAuthor" match="book" use="author" />
<xsl:template match="bookstore">
    <xsl:apply-templates select="key('bookByAuthor', 'J.R.R. Tolkien')" />
</xsl:template>

<xsl:template match="book">
    <li>
        <strong>Title:</strong> <xsl:value-of select="title" />
    </li>
</xsl:template>
```

✅ **Explanation:**
- `xsl:key` defines a lookup key `bookByAuthor` based on the `author` element.
- `key()` retrieves books by matching the author name dynamically.

---

## 🔥 7. Handling Multiple Output Files: `xsl:result-document` 📝

Mia 🎓 and Alex 🧠 needed to generate **multiple output files** from a single XML source.

---

### 🎯 Using `xsl:result-document` to Generate Multiple Outputs
```xml
<xsl:for-each select="bookstore/book">
    <xsl:result-document href="{title}.html" method="html">
        <html>
            <body>
                <h1><xsl:value-of select="title" /></h1>
                <p><strong>Author:</strong> <xsl:value-of select="author" /></p>
            </body>
        </html>
    </xsl:result-document>
</xsl:for-each>
```

✅ **Explanation:**
- `xsl:result-document` generates multiple HTML files, one per book.
- `href="{title}.html"` dynamically names the output file based on the book title.

---

## 🌟 8. Advanced String Manipulation: `xsl:string` and `xsl:replace` 🎯

Mia 🎓 and Alex 🧠 wanted to manipulate text and clean up their XML data.

---

### 🎯 Replacing Substrings Using `xsl:replace`
```xml
<xsl:variable name="formattedTitle" select="replace(title, 'The ', '')" />
<xsl:value-of select="$formattedTitle" />
```

✅ **Explanation:**
- `replace()` removes the word "The" from the title.

---

## 🎁 Advanced XSLT Summary: Your XML Transformation Toolkit 🎨

With **Advanced XSLT**, Mia 🎓 and Alex 🧠 can:
- 📚 **Sort and Group** XML data dynamically.
- 🔁 **Process Nested Structures** with recursive templates.
- 🎯 **Use Parameters and Variables** for flexible transformations.
- 📝 **Generate Multiple Outputs** from a single XML.
- ⚡ **Use Keys and Lookup** to optimize data processing.
- 🔥 **Manipulate Strings and Text** for data cleanup.

