# 🐛 Bug #02 — Cross-Site Scripting (XSS)

🔎 **1 Day → 1 Vulnerability → 1 Lesson Learned**

If you're also a beginner in Bug Bounty Hunting, follow this series to learn the fundamentals of web security, understand common vulnerabilities, and build your knowledge step by step.

This is just the beginning. 🚀

---

## 🔎 What's XSS?

Cross-Site Scripting (XSS) is a web security vulnerability that occurs when an application allows untrusted user input to be interpreted as executable content in a user's browser.

An attacker may exploit improper input handling and output encoding to inject HTML or JavaScript into a web page.

If successful, the injected JavaScript executes within the security context of the vulnerable website.

Depending on the application's functionality, this may allow an attacker to manipulate page content, perform unauthorized actions within a victim's session, or access information available to the injected script.

**The problem isn't accepting user input.**

⚠️ The problem is allowing untrusted input to become executable content in the browser.

---

## 👥 Example

Imagine a website with a search functionality.

A user enters:

`Hello Anas`

The application processes the input and displays:

`Search results for: Hello Anas`

This is normal behavior.

However, imagine the application does not properly handle special HTML characters.

A user supplies:

```html
<script>alert(1)</script>
```

If the application inserts this input into an executable HTML context without proper protection, the browser may execute the JavaScript.

The problem is not the Search Bar itself.

The problem is how the application processes and renders user-controlled input.

---

## ❓ What Are the Main Types of XSS?

XSS is commonly classified into three main types:

1. Reflected XSS
2. Stored XSS (Persistent XSS)
3. DOM-Based XSS

Blind XSS is an important testing scenario, often associated with Stored XSS.

---

# 1. Reflected XSS

<badge>Non-Persistent XSS</badge>

### 📖 Definition

Reflected XSS occurs when an application receives user-controlled input through an HTTP request and immediately includes it in the HTTP response without proper output encoding.

The input is reflected directly in the response and is not necessarily stored in the database.

### 👥 Example Scenario

Imagine a website with a search page.

1. A user enters a search query.
2. The browser sends an HTTP request to the server.
3. The backend processes the query.
4. The server includes the query in the HTML response.
5. The browser interprets the returned content.
6. If the input is inserted into an executable context, JavaScript may execute.

### 📩 Example HTTP Request

```http
GET /search?q=Anas HTTP/1.1
Host: example.com
```

The application receives the `q` parameter and uses it to generate the search results page.

### ❌ Vulnerable Code

```javascript
app.get("/search", (req, res) => {
    const query = req.query.q;

    res.send(`
        <h1>Search results for: ${query}</h1>
    `);
});
```

**What's wrong?**

The application directly inserts user-controlled input into an HTML response.

There is no context-aware output encoding.

### 🧪 Example Test Input

```html
<script>alert(1)</script>
```

If the application inserts this value into an executable HTML context without protection, JavaScript may execute.

### 🔍 How to Test Reflected XSS

1. Identify a functionality that accepts user input.
2. Enter a normal value.
3. Open Burp Suite → Proxy → HTTP History.
4. Identify the request containing your input.
5. Send the request to Repeater.
6. Inspect the HTTP response.
7. Determine where your input appears.
8. Test the rendering behavior in your authorized lab.
9. Verify whether JavaScript actually executes.

### ✅ Secure Code

```javascript
app.get("/search", (req, res) => {
    const query = req.query.q;

    res.render("search", {
        query: query
    });
});
```

The template must automatically escape HTML output.

### 🧠 Key Concept

Reflected XSS:

**Input → HTTP Request → Server → HTTP Response → Browser**

The input is reflected immediately rather than being stored for later display.

---

# 2. Stored XSS (Persistent XSS)

<badge color="warning">Persistent XSS</badge>

### 📖 Definition

Stored XSS occurs when an application stores untrusted user input and later displays it to users without proper output encoding.

Unlike Reflected XSS, the malicious input can remain stored in the application's database.

### 👥 Example Scenario

Imagine an online store with a product review section.

1. User A submits a product review.
2. The backend receives the review.
3. The application stores it in the database.
4. User B opens the product page.
5. The backend retrieves the stored review.
6. The browser renders the review unsafely.
7. JavaScript may execute in User B's browser.

### 📩 Example HTTP Request

```http
POST /comments HTTP/1.1
Host: example.com
Content-Type: application/json

{
    "comment": "Great product!"
}
```

The backend receives the comment and stores it.

### ❌ Vulnerable Code

**Saving the comment:**

```javascript
app.post("/comments", (req, res) => {
    const comment = req.body.comment;

    database.save(comment);

    res.send("Comment saved");
});
```

**Displaying the stored comment:**

```javascript
res.send(`
    <div>
        ${comment}
    </div>
`);
```

**What's wrong?**

The application stores untrusted input and later inserts it into HTML without proper output encoding.

Storing user input is not itself the vulnerability.

The security issue occurs when the stored content is rendered unsafely.

### 🧪 Example Test Input

In an authorized test environment:

```html
<img src=x onerror=alert(1)>
```

If the stored content is later rendered as HTML and the event handler executes, this demonstrates an XSS issue.

### 🔍 How to Test Stored XSS

1. Identify functionalities that store user-generated content.
2. Examples: comments, product reviews, profile descriptions.
3. Submit a harmless test input in your lab.
4. Check whether the content is saved.
5. Refresh the page.
6. Check whether the input remains.
7. Open the content using another authorized test account.
8. Verify whether JavaScript executes when the stored content is displayed.

### ✅ Secure Code

When displaying comments, use an HTML template with automatic escaping:

```html
<div>
    {{ comment }}
</div>
```

This example assumes a template engine where `{{ comment }}` escapes HTML by default.

### 🧠 Key Concept

Stored XSS:

**Input → Backend → Database → Retrieval → Browser → Potential Execution**

The input persists and may affect multiple users who view the stored content.

---

# 3. DOM-Based XSS

<badge color="info">Client-Side XSS</badge>

### 📖 Definition

DOM-Based XSS occurs when client-side JavaScript takes untrusted input and uses it in an unsafe DOM operation.

Unlike traditional Reflected XSS, the vulnerability may occur entirely in the browser without the server generating an unsafe HTML response.

### 👥 Example Scenario

Imagine a website that displays a username from the URL.

The URL contains:

```text
https://example.com/profile?name=Anas
```

The JavaScript reads the `name` parameter and inserts it into the page.

If the application uses an unsafe DOM operation, attacker-controlled input may be interpreted as HTML.

### 💻 Vulnerable Code

```javascript
const params = new URLSearchParams(
    window.location.search
);

const name = params.get("name");

document.getElementById("output").innerHTML = name;
```

**What's wrong?**

The application uses `innerHTML` to insert untrusted data.

`innerHTML` interprets strings as HTML instead of treating them as plain text.

### 🧪 Example Test Input

In a local lab, use:

```html
<img src=x onerror=alert(1)>
```

If the input reaches the `innerHTML` sink without effective protection, the browser may execute the event handler.

### 🔍 How to Test DOM-Based XSS

1. Open the application in Chrome.
2. Press F12.
3. Navigate to Sources.
4. Search the JavaScript files for DOM manipulation methods.
5. Look for potentially dangerous sinks such as `innerHTML`.
6. Identify where the input comes from.
7. Trace whether user-controlled data reaches the sink.
8. Test the behavior in your authorized environment.
9. Confirm whether JavaScript executes.

### ✅ Secure Code

```javascript
const params = new URLSearchParams(
    window.location.search
);

const name = params.get("name");

document.getElementById("output").textContent = name;
```

`textContent` treats the supplied value as text rather than parsing it as HTML.

### 🧠 Key Concept

DOM-Based XSS:

**User Input → JavaScript → DOM Manipulation → Potential JavaScript Execution**

The main issue is unsafe client-side processing of untrusted data.

---

# 4. Blind XSS

<badge color="discovery">Important Testing Scenario</badge>

### 📖 Definition

Blind XSS occurs when submitted input executes in a context that the person submitting it cannot immediately observe.

It is commonly associated with Stored XSS.

### 👥 Example Scenario

Imagine a website with a customer support system.

1. A customer submits a support ticket.
2. The backend stores the ticket.
3. An administrator opens the ticket in an internal dashboard.
4. The dashboard displays the submitted content unsafely.
5. JavaScript executes in the administrator's browser.

The person submitting the ticket may never see the execution themselves.

### ❌ Vulnerable Code

```javascript
app.post("/support", (req, res) => {
    const message = req.body.message;

    database.save(message);

    res.send("Ticket submitted");
});
```

Later, the administrative dashboard displays:

```javascript
res.send(`
    <div class="ticket">
        ${ticket.message}
    </div>
`);
```

The application stores the message and later renders it without proper output encoding.

### 🔍 How to Test Blind XSS

1. Identify inputs that are stored and reviewed by another role.
2. Examples: support tickets, feedback forms, administrative notes.
3. Test only in an authorized environment.
4. Determine where the submitted content is displayed.
5. Inspect the rendering context.
6. Use a harmless proof of concept to verify execution.

A controlled callback-based detector can help identify delayed execution in a dedicated lab.

Never collect other users' session credentials or private information.

### 🧠 Key Concept

Blind XSS is not a completely separate root-cause category.

It describes a situation where XSS execution occurs in a context that the submitter cannot immediately observe.

---

## ℹ️ New Concepts

### ☑️ 1. DOM (Document Object Model)

The DOM is the browser's representation of an HTML document as a tree of objects.

JavaScript can interact with these objects to modify page content and structure.

Example:

```javascript
document.getElementById("output");
```

This selects an HTML element with the ID `output`.

### ☑️ 2. Source

A Source is where potentially untrusted data enters an application or client-side JavaScript.

Examples:

```javascript
location.search
location.hash
document.referrer
```

These can contain user-controlled information.

### ☑️ 3. Sink

A Sink is an operation where data is used in a potentially dangerous way.

Examples:

```javascript
innerHTML
outerHTML
document.write()
insertAdjacentHTML()
```

These operations may interpret strings as HTML.

Finding a sink alone does not prove XSS. You must establish that attacker-controlled input can reach it without effective protection.

### ☑️ 4. Input Validation

Input validation checks whether supplied data meets the application's expected requirements.

For example, an age field should accept an appropriate numeric value.

However, input validation alone is not a complete XSS defense.

### ☑️ 5. Output Encoding

Output encoding transforms special characters into representations that are treated as data rather than executable HTML.

Example:

```text
<  →  &lt;
>  →  &gt;
```

Output encoding must match the context in which the data is displayed.

### ☑️ 6. Content Security Policy (CSP)

CSP is a browser security mechanism that allows websites to restrict which sources of scripts and other resources can be loaded or executed.

It provides an additional security layer against certain XSS attacks.

However, CSP does not replace proper output encoding and safe DOM manipulation.

### ☑️ 7. HTTP Requests & Responses

HTTP is the communication protocol between a browser and a server.

In XSS testing, understanding requests and responses helps identify how user-controlled data moves through the application.

Example:

```http
GET /search?q=Anas HTTP/1.1
Host: example.com
```

The backend receives the request and returns an HTTP response.

The important question is:

Does the application safely handle the supplied input before displaying it in the browser?

---

## 💻 The Code

### ❌ Vulnerable Version

```javascript
app.get("/search", (req, res) => {
    const query = req.query.q;

    res.send(`
        <h1>Search results for: ${query}</h1>
    `);
});
```

The application inserts user-controlled input directly into an HTML response.

If the input is interpreted as executable content, Reflected XSS may occur.

### ✅ Secure Version

```javascript
app.get("/search", (req, res) => {
    const query = req.query.q;

    res.render("search", {
        query: query
    });
});
```

The template engine must use automatic HTML escaping.

For client-side DOM manipulation, prefer:

```javascript
element.textContent = userInput;
```

Instead of:

```javascript
element.innerHTML = userInput;
```

**Important:** HTML escaping, JavaScript encoding, CSS encoding, and URL encoding are different. Security depends on using the correct protection for each output context.

---

## 🐛 The Bug

The underlying security issue is improper handling of untrusted input.

An application may accept user-controlled data and later:

- Insert it into HTML without proper encoding.
- Store it and display it to other users unsafely.
- Pass it into dangerous DOM operations.
- Allow user-controlled content to execute JavaScript.

### ❌ Vulnerable Logic

User Input → Unsafe HTML Rendering → Browser Interprets Content

### ✅ Secure Logic

User Input → Appropriate Validation → Context-Aware Output Encoding → Safe Browser Rendering

The objective is to ensure that untrusted input remains data instead of becoming executable content.

---

## 🔬 How to Investigate XSS Using Burp Suite

1. Open the application in your browser.
2. Navigate to a functionality that accepts user input.
3. Open Burp Suite → Proxy → HTTP History.
4. Identify the request containing your input.
5. Send the request to Repeater.
6. Inspect the server response.
7. Determine where your input appears.
8. Identify whether the input is reflected, stored, or processed by client-side JavaScript.
9. Inspect the DOM using Chrome DevTools.
10. Verify JavaScript execution using a harmless proof of concept inside an authorized lab.

**Remember:** Input reflection, HTML rendering, and JavaScript execution are three different observations. Do not confuse them.

---

## 🧠 What Did We Learn?

- XSS is about unintended JavaScript execution in a browser.
- Reflected XSS returns user input through a response.
- Stored XSS saves user input and displays it later.
- DOM-Based XSS involves unsafe client-side DOM manipulation.
- Blind XSS may execute in a different user's context.
- HTML Injection does not automatically mean XSS.
- Sources represent where untrusted data enters.
- Sinks represent where data is processed.
- `innerHTML` can be dangerous when used with untrusted input.
- `textContent` is generally safer for inserting plain text.
- Output encoding must match the context.
- Burp Suite helps inspect requests and responses.
- Chrome DevTools helps investigate browser-side behavior.

**Lesson learned:**

Never trust user-controlled input. Ensure that untrusted data cannot become executable content in the browser.

---

## 🎯 Let's Play a Quiz!

### Question 1

What is the main characteristic of XSS?

A) Changing a user's password.

B) Executing injected JavaScript in a user's browser context.

C) Accessing another user's database record.

D) Modifying an HTTP request method.

### Question 2

What is the main difference between Reflected XSS and Stored XSS?

A) Reflected XSS only works with POST requests.

B) Stored XSS requires Burp Suite.

C) Reflected XSS is returned through a request, while Stored XSS persists and is displayed later.

D) They are exactly the same.

### Question 3

A website stores a comment and executes its JavaScript when another user opens the comments section. What type of vulnerability could this represent?

A) Reflected XSS.

B) Stored XSS.

C) IDOR.

D) CSRF.

### Question 4

What does `innerHTML` do?

A) Always encrypts user input.

B) Inserts content as plain text.

C) Interprets a string as HTML.

D) Validates user permissions.

### Question 5

What is the main difference between HTML Injection and XSS?

A) HTML Injection always executes JavaScript.

B) XSS involves JavaScript execution, while HTML Injection may only modify page structure or content.

C) They are identical.

D) HTML Injection only happens in databases.

### Question 6 🔥

A website uses:

```javascript
const input = location.hash;

document.getElementById("result").innerHTML = input;
```

What should you investigate?

A) Whether the backend checks authorization.

B) Whether user-controlled data reaches an unsafe DOM sink.

C) Whether the database stores numeric IDs.

D) Whether the server uses HTTPS.

---

## 🏁 End of Bug #02

**Vulnerability:** Cross-Site Scripting (XSS)

**Category:** Injection

**Main cause:** Improper handling and rendering of untrusted input.

**Main types:** Reflected XSS, Stored XSS, DOM-Based XSS.

**Lesson:** Never allow untrusted data to become executable content in the browser.

➡️ **Next: Bug #03 — SQL Injection (SQLi)**

---

*Learning Environment: OWASP Juice Shop, Burp Suite Community Edition, Google Chrome DevTools.*

*All practical testing should be performed on applications you own or are explicitly authorized to test.*
