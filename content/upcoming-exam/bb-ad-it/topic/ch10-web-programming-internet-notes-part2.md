# ch10-WP,IT,CSA - Part 2

# 🌐 Web Programming, Internet Technology ও Client-Server Architecture — Part 2

> **Bangladesh Bank Assistant Director (ICT) — Preliminary MCQ Exam Notes**
> **Part 2 কভার করে:** HTML/CSS → JavaScript → Server-side Technologies → Web Services ও APIs
> **Source:** নিজের জ্ঞান (Book/PDF নেই)। যেখানে নিশ্চিত নই, সেখানে "নিশ্চিত নই" লেখা আছে। মতভেদ থাকলে ⚠️ চিহ্ন আছে।

**Part 2 সূচি**

| Section | বিষয়                                                                                 |
| ------- | ------------------------------------------------------------------------------------- |
| 4       | HTML (Tags, Forms, Semantic, HTML5) ও CSS (Selectors, Box Model, Flexbox, Responsive) |
| 5       | JavaScript (DOM, Events, AJAX, JSON), Client-side vs Server-side Scripting            |
| 6       | Server-side Technologies (PHP, Node.js, ASP.NET, JSP), Web Server, Application Server |
| 7       | Web Services ও APIs (REST, SOAP, GraphQL, XML vs JSON, Microservices, Middleware)     |
| 8       | Important MCQs (২০টি)                                                                 |
| 9       | Quick Revision & Memory Tricks                                                        |

---

# Section 4: HTML ও CSS

## 4.1 HTML — Topic Introduction

**Definition:** **HTML (HyperText Markup Language)** is the standard **markup language** used to structure the content of web pages.
**ব্যাখ্যা:** HTML ওয়েব পেজের **কাঠামো** (Heading, Paragraph, Image, Link, Form) তৈরি করে। এটি **Markup Language**, **Programming Language নয়** (এতে Logic, Loop, Condition নেই)।

**তিন ভাষার ভূমিকা:**

| ভাষা           | ভূমিকা                 | উপমা (বাড়ি)      |
| -------------- | ---------------------- | ----------------- |
| **HTML**       | Structure/Content      | কাঠামো ও দেয়াল   |
| **CSS**        | Style/Presentation     | রং ও সাজসজ্জা     |
| **JavaScript** | Behavior/Interactivity | বিদ্যুৎ ও কলকব্জা |

**সংস্করণ ইতিহাস:**

| সংস্করণ             | সাল                                    | মন্তব্য                                            |
| ------------------- | -------------------------------------- | -------------------------------------------------- |
| HTML (প্রথম বর্ণনা) | 1991                                   | Tim Berners-Lee                                    |
| HTML 2.0            | 1995                                   | প্রথম আনুষ্ঠানিক Standard                          |
| HTML 3.2            | 1997                                   | W3C Recommendation                                 |
| **HTML 4.01**       | 1999                                   | বহুদিন Standard ছিল                                |
| XHTML 1.0           | 2000                                   | XML-নিয়মে কঠোর HTML                               |
| **HTML5**           | **2014** (W3C Recommendation, অক্টোবর) | Audio/Video, Canvas, Semantic Element, Web Storage |

> ⚠️ **Note:** বর্তমানে HTML-এর উন্নয়ন ও রক্ষণাবেক্ষণ করে **WHATWG** ("HTML Living Standard")। সাধারণ পরীক্ষায় "HTML5 = 2014" ও "W3C" উত্তর হিসেবে আসে।

### HTML Document-এর মৌলিক কাঠামো

```html
<!DOCTYPE html>
<!-- Document Type Declaration (HTML5) -->
<html lang="bn">
  <head>
    <meta charset="UTF-8" />
    <!-- Character Encoding -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>পাতার শিরোনাম</title>
    <!-- Browser Tab-এ দেখায় -->
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <h1>প্রধান শিরোনাম</h1>
    <p>এটি একটি অনুচ্ছেদ।</p>
  </body>
</html>
```

**মূল ধারণা:**

- **`<!DOCTYPE html>`** কোনো HTML **Tag নয়**; এটি Browser-কে জানায় যে Document HTML5।
- **`<head>`**-এর কনটেন্ট Page-এ সরাসরি দেখা যায় না (Title বাদে Tab-এ দেখায়); **`<body>`**-এর কনটেন্টই Page-এ দেখা যায়।
- **Element = Start Tag + Content + End Tag** (যেমন `<p>লেখা</p>`)।
- **Void/Empty Element** (End Tag নেই): `<br>`, `<hr>`, `<img>`, `<input>`, `<meta>`, `<link>`।
- HTML Tag ও Attribute নাম **Case-insensitive**।
- HTML Comment: `<!-- মন্তব্য -->`।
- **Attribute:** Element-এর বাড়তি তথ্য (`name="value"` আকারে), যেমন `href`, `src`, `alt`, `id`, `class`, `style`।

### Block vs Inline Element

| বৈশিষ্ট্য        | **Block**                                                                       | **Inline**                                   |
| ---------------- | ------------------------------------------------------------------------------- | -------------------------------------------- |
| নতুন লাইন        | **নতুন লাইনে শুরু** হয়                                                         | একই লাইনে থাকে                               |
| প্রস্থ           | পুরো উপলব্ধ প্রস্থ নেয়                                                         | শুধু প্রয়োজনীয় প্রস্থ                      |
| Width/Height সেট | **করা যায়**                                                                    | সাধারণত করা যায় না                          |
| উদাহরণ           | `<div>`, `<p>`, `<h1>`–`<h6>`, `<ul>`, `<ol>`, `<table>`, `<form>`, `<section>` | `<span>`, `<a>`, `<strong>`, `<em>`, `<img>` |

### গুরুত্বপূর্ণ Tag

| Tag                                          | কাজ                                                                  |
| -------------------------------------------- | -------------------------------------------------------------------- |
| `<h1>` – `<h6>`                              | Heading (**h1 সবচেয়ে বড়/গুরুত্বপূর্ণ**, h6 সবচেয়ে ছোট)            |
| `<p>`                                        | Paragraph                                                            |
| `<br>` / `<hr>`                              | লাইন ভাঙা / আনুভূমিক রেখা                                            |
| `<a href="url">`                             | **Hyperlink** (`target="_blank"` নতুন Tab-এ খোলে)                    |
| `<img src="" alt="">`                        | Image (`alt` = বিকল্প লেখা; Accessibility ও SEO-র জন্য গুরুত্বপূর্ণ) |
| `<ul>` / `<ol>` / `<li>`                     | Unordered (বুলেট) / Ordered (ক্রমিক) List ও List Item                |
| `<table>`, `<tr>`, `<th>`, `<td>`            | Table, Row, Header Cell, Data Cell                                   |
| `<thead>`, `<tbody>`, `<tfoot>`, `<caption>` | Table-এর অংশ                                                         |
| `<div>` / `<span>`                           | জেনেরিক **Block** / **Inline** Container (কোনো অর্থ বহন করে না)      |
| `<strong>` / `<em>`                          | **গুরুত্বপূর্ণ** (Bold) / জোর (Italic), অর্থসহ (Semantic)            |
| `<b>` / `<i>`                                | শুধু Bold / Italic রূপ (Presentational)                              |

**Table-এর বিশেষ Attribute:** `colspan` (একাধিক Column জুড়ে), `rowspan` (একাধিক Row জুড়ে)।

**Link-এর ধরন:** `mailto:abc@example.com` (Email Client খোলে), `tel:` (ফোন কল), `#id` (একই Page-এর অংশে যাওয়া)।

> **Trap:** `<link>` Tag **Stylesheet/Resource সংযুক্ত** করে (`<head>`-এ); Hyperlink-এর জন্য `<a>` লাগে। `href` একটি **Attribute**, Tag নয়।

### HTML Form

**Definition:** An HTML **form** collects user input and sends it to a server for processing.

```html
<form action="/register" method="post">
  <label for="name">নাম:</label>
  <input type="text" id="name" name="name" required />

  <input type="email" name="email" placeholder="ইমেইল" />
  <input type="password" name="pass" />

  <input type="radio" name="gender" value="male" /> পুরুষ
  <input type="radio" name="gender" value="female" /> নারী

  <input type="checkbox" name="hobby" value="reading" /> পড়া

  <select name="dept">
    <option value="cse">CSE</option>
    <option value="eee">EEE</option>
  </select>

  <textarea name="msg" rows="3"></textarea>
  <button type="submit">জমা দিন</button>
</form>
```

**Form Attribute:**

| Attribute   | অর্থ                                                                          |
| ----------- | ----------------------------------------------------------------------------- |
| **action**  | ডেটা কোন URL-এ যাবে                                                           |
| **method**  | `get` (Default) বা `post`                                                     |
| **enctype** | Encoding; **ফাইল Upload-এ `multipart/form-data`** (সাথে `method="post"` লাগে) |

**`<input>`-এর ধরন (type):** `text`, `password`, `email`, `number`, `date`, `checkbox`, `radio`, `file`, `submit`, `reset`, `button`, `hidden`, `range`, `color`, `url`, `tel`, `search`।

**Input Attribute:** `name`, `value`, `placeholder`, `required`, `readonly`, `disabled`, `maxlength`, `min`/`max`, `pattern` (Regex), `autofocus`।

**গুরুত্বপূর্ণ নিয়ম:**

- Server-এ ডেটা **`name` Attribute দিয়ে** যায়; `name` না থাকলে Field-এর মান পাঠানো হয় না।
- **`radio`** Button একই `name` দিলে একটি Group হয় (একবারে **একটি** বাছাই)। **`checkbox`** এ একাধিক বাছাই সম্ভব।
- **`<label for="id">`** Label ক্লিক করলে সংশ্লিষ্ট Input-এ Focus যায় (Accessibility)।
- `fieldset` + `legend`: সম্পর্কিত Field একসাথে গ্রুপ করে।
- **`readonly` Field Submit হয়**, কিন্তু **`disabled` Field Submit হয় না**। (পরীক্ষকের প্রিয় ফাঁদ)
- HTML5 Built-in Validation (`required`, `type="email"`, `pattern`) ব্যবহারকারীর Browser-এ হয়; Server-side Validation এর বিকল্প **নয়** (Section 5-এ বিস্তারিত)।

### HTML5 Semantic Elements

**Definition:** **Semantic elements** clearly describe their meaning to both the browser and the developer.
**ব্যাখ্যা:** `<div>` বললে কিছু বোঝা যায় না, কিন্তু `<nav>` বললে বোঝা যায় এটি Navigation Menu।

| Element                     | অর্থ                                           |
| --------------------------- | ---------------------------------------------- |
| `<header>`                  | Page/Section-এর শিরোভাগ (Logo, Title)          |
| `<nav>`                     | Navigation Link-এর সেট                         |
| `<main>`                    | Page-এর প্রধান কনটেন্ট (**প্রতি Page-এ একটি**) |
| `<section>`                 | বিষয়ভিত্তিক বিভাগ                             |
| `<article>`                 | স্বয়ংসম্পূর্ণ কনটেন্ট (ব্লগ পোস্ট, সংবাদ)     |
| `<aside>`                   | পার্শ্ববর্তী/সম্পূরক কনটেন্ট (Sidebar)         |
| `<footer>`                  | পাদদেশ (Copyright, Contact)                    |
| `<figure>` + `<figcaption>` | ছবি/Diagram ও তার ক্যাপশন                      |
| `<mark>`                    | হাইলাইট করা লেখা                               |
| `<time>`                    | সময়/তারিখ                                     |
| `<details>` + `<summary>`   | ভাঁজযোগ্য (Expandable) তথ্য                    |

**Non-semantic:** `<div>`, `<span>` (কোনো অর্থ নেই)।

**সুবিধা:** Accessibility (Screen Reader), **SEO**, Code পঠনযোগ্যতা ও রক্ষণাবেক্ষণ।

### HTML5-এর নতুন বৈশিষ্ট্য

| বৈশিষ্ট্য                  | বিবরণ                                                         |
| -------------------------- | ------------------------------------------------------------- |
| **Semantic Elements**      | header, nav, section, article, footer ইত্যাদি                 |
| **Multimedia**             | `<audio>`, `<video>` (Flash/Plugin ছাড়া)                     |
| **`<canvas>`**             | JavaScript দিয়ে 2D গ্রাফিক্স আঁকা (**Pixel/Raster-ভিত্তিক**) |
| **Inline SVG**             | **Vector** গ্রাফিক্স (XML-ভিত্তিক, DOM-এর অংশ)                |
| **নতুন Input Type**        | email, date, number, range, color, url, tel                   |
| **Web Storage**            | `localStorage`, `sessionStorage`                              |
| **Geolocation API**        | ব্যবহারকারীর অবস্থান (অনুমতিসাপেক্ষে)                         |
| **Web Workers, WebSocket** | Background Script, দ্বিমুখী (Full-duplex) যোগাযোগ             |
| **Drag and Drop API**      | টেনে এনে ছাড়ার সুবিধা                                        |

**HTML5-এ বাতিল (Deprecated) Tag:** `<font>`, `<center>`, `<marquee>`, `<frame>`, `<frameset>`, `<big>`। (এগুলোর কাজ CSS দিয়ে করা হয়।)

> **Trap:** Canvas = **Raster (Pixel)**, জুম করলে ঝাপসা; SVG = **Vector**, জুম করলেও স্পষ্ট।

## 4.2 CSS — Topic Introduction

**Definition:** **CSS (Cascading Style Sheets)** is a style sheet language used to describe the presentation (layout, colors, fonts) of HTML documents.

- প্রস্তাবক: **Håkon Wium Lie** (1994); **CSS1** 1996, **CSS2** 1998; **CSS3** আলাদা **Module**-এর সমষ্টি (একক "CSS3 Version" নয়)।
- নিয়ন্ত্রক সংস্থা: **W3C**।
- CSS Comment: `/* মন্তব্য */`।

**Syntax:**

```css
selector {
  property: value;
}
/* উদাহরণ */
h1 {
  color: blue;
  font-size: 24px;
}
```

### CSS প্রয়োগের তিন পদ্ধতি

| পদ্ধতি       | কীভাবে                                                        | বৈশিষ্ট্য                                         |
| ------------ | ------------------------------------------------------------- | ------------------------------------------------- |
| **Inline**   | Element-এর `style` Attribute                                  | একটি Element-এই কাজ করে; **সর্বোচ্চ Specificity** |
| **Internal** | `<head>`-এর ভেতর `<style>` Tag                                | শুধু ওই Page-এ কাজ করে                            |
| **External** | আলাদা `.css` File, `<link rel="stylesheet" href="style.css">` | **একাধিক Page-এ ব্যবহারযোগ্য; সর্বোত্তম অনুশীলন** |

> **নিয়ম:** Specificity সমান হলে **পরে লেখা (Later) Rule জেতে**। `!important` সাধারণ Specificity-র ঊর্ধ্বে।

### CSS Selectors

| Selector           | Syntax                                       | অর্থ                                         |
| ------------------ | -------------------------------------------- | -------------------------------------------- |
| Universal          | `*`                                          | সব Element                                   |
| Element/Type       | `p`                                          | সব `<p>`                                     |
| **Class**          | `.box`                                       | `class="box"` যুক্ত সব Element               |
| **ID**             | `#header`                                    | `id="header"` যুক্ত **একটি** Element         |
| Group              | `h1, h2, p`                                  | একাধিক Selector একসাথে                       |
| Descendant         | `div p`                                      | `div`-এর ভেতরের **সব** `p` (যেকোনো গভীরতায়) |
| Child              | `div > p`                                    | `div`-এর **সরাসরি** সন্তান `p`               |
| Adjacent Sibling   | `h1 + p`                                     | `h1`-এর **ঠিক পরের** `p`                     |
| General Sibling    | `h1 ~ p`                                     | `h1`-এর পরের **সব** Sibling `p`              |
| Attribute          | `input[type="text"]`                         | নির্দিষ্ট Attribute-যুক্ত Element            |
| **Pseudo-class**   | `a:hover`, `li:first-child`, `:nth-child(2)` | Element-এর **অবস্থা**                        |
| **Pseudo-element** | `p::first-line`, `::before`, `::after`       | Element-এর **নির্দিষ্ট অংশ**                 |

**Class vs ID:**

| বৈশিষ্ট্য          | **Class**            | **ID**              |
| ------------------ | -------------------- | ------------------- |
| Selector চিহ্ন     | `.` (ডট)             | `#` (হ্যাশ)         |
| একই Page-এ ব্যবহার | **একাধিক** Element-এ | **একবারই** (Unique) |
| একটি Element-এ     | একাধিক Class         | একটি ID             |
| Specificity        | কম (10)              | **বেশি (100)**      |

**Specificity (অগ্রাধিকার) হিসাব:**

| ধরন                                | মান     |
| ---------------------------------- | ------- |
| Inline Style                       | 1000    |
| **ID** Selector                    | **100** |
| **Class**, Attribute, Pseudo-class | **10**  |
| Element, Pseudo-element            | **1**   |
| Universal `*`                      | 0       |

**উদাহরণ:** `div p` = 1 + 1 = **2**; `.box p` = 10 + 1 = **11**; `#main .box p` = 100 + 10 + 1 = **111**।

> **Pseudo-class (`:`) বনাম Pseudo-element (`::`):** একক কোলন = অবস্থা (`:hover`); দ্বৈত কোলন = অংশ (`::before`)।

**Inheritance (উত্তরাধিকার):** কিছু Property Parent থেকে Child-এ **উত্তরাধিকারসূত্রে** যায় (`color`, `font-family`, `font-size`, `line-height`); কিছু যায় না (`margin`, `padding`, `border`, `background`)।

### CSS Box Model

**Definition:** Every HTML element is treated as a rectangular box made of **content, padding, border, and margin**.

```
┌──────────────────────────────────────────┐
│                MARGIN                    │  ← বাইরের ফাঁকা জায়গা (স্বচ্ছ)
│   ┌──────────────────────────────────┐   │
│   │             BORDER               │   │  ← সীমারেখা
│   │   ┌──────────────────────────┐   │   │
│   │   │         PADDING          │   │   │  ← Content ও Border-এর মাঝের ফাঁক
│   │   │   ┌──────────────────┐   │   │   │
│   │   │   │     CONTENT      │   │   │   │  ← লেখা/ছবি
│   │   │   └──────────────────┘   │   │   │
│   │   └──────────────────────────┘   │   │
│   └──────────────────────────────────┘   │
└──────────────────────────────────────────┘
```

**ভেতর থেকে বাইরে ক্রম:** **Content → Padding → Border → Margin**।

| অংশ         | কাজ                                                                                      |
| ----------- | ---------------------------------------------------------------------------------------- |
| **Content** | আসল লেখা/ছবি                                                                             |
| **Padding** | Content ও Border-এর মধ্যবর্তী ফাঁক (Background রং **এখানেও** প্রযোজ্য)                   |
| **Border**  | Padding-এর বাইরের রেখা                                                                   |
| **Margin**  | Border-এর বাইরে অন্য Element থেকে দূরত্ব (**সর্বদা স্বচ্ছ**, Background রং প্রযোজ্য নয়) |

**`box-sizing` ও আকার হিসাব:**

| `box-sizing`              | `width` আসলে কী বোঝায়                                   |
| ------------------------- | -------------------------------------------------------- |
| **content-box** (Default) | শুধু **Content**-এর প্রস্থ; Padding ও Border **যোগ হয়** |
| **border-box**            | **Content + Padding + Border** মিলিয়ে মোট প্রস্থ        |

**ধাপে ধাপে উদাহরণ:** `width: 200px; padding: 20px; border: 5px; margin: 10px`

```
content-box:
  দৃশ্যমান প্রস্থ = 200 + (20 × 2) + (5 × 2) = 200 + 40 + 10 = 250 px
  Margin সহ মোট জায়গা = 250 + (10 × 2) = 270 px

border-box:
  দৃশ্যমান প্রস্থ = 200 px (Padding ও Border এর ভেতরেই)
  Margin সহ মোট জায়গা = 200 + (10 × 2) = 220 px
```

**মূল নিয়ম:**

- **Margin Collapse:** পাশাপাশি দুটি Block Element-এর **উল্লম্ব (Vertical) Margin** মিলে যায়; ফলাফল **দুটির বড়টি** (যোগফল নয়)। যেমন 20px ও 30px Margin হলে ফাঁক **30px**।
- **Margin ঋণাত্মক হতে পারে, Padding পারে না**।
- Margin/Padding শর্টহ্যান্ড: `margin: 10px 20px 30px 40px` = **উপর, ডান, নিচ, বাম** (ঘড়ির কাঁটার দিকে)।

### গুরুত্বপূর্ণ আরও CSS ধারণা

**Unit:**

| Unit        | সম্পর্ক                                            |
| ----------- | -------------------------------------------------- |
| `px`        | Absolute (পর্দার পিক্সেল)                          |
| `%`         | Parent-এর সাপেক্ষে                                 |
| **`em`**    | **Parent-এর** Font Size-এর সাপেক্ষে                |
| **`rem`**   | **Root (`html`) Element-এর** Font Size-এর সাপেক্ষে |
| `vw` / `vh` | Viewport-এর প্রস্থ/উচ্চতার 1%                      |

**`display`:** `block`, `inline`, `inline-block`, `none`, `flex`, `grid`।

> **Trap: `display: none` বনাম `visibility: hidden`:** `display: none` Element-কে Layout থেকে **সম্পূর্ণ সরিয়ে দেয়** (জায়গা নেয় না); `visibility: hidden` Element **লুকায় কিন্তু জায়গা দখল করে রাখে**।

**`position`:**

| মান          | আচরণ                                                          |
| ------------ | ------------------------------------------------------------- |
| **static**   | Default; স্বাভাবিক প্রবাহ                                     |
| **relative** | নিজের স্বাভাবিক অবস্থানের সাপেক্ষে সরে                        |
| **absolute** | **নিকটতম Positioned Ancestor**-এর সাপেক্ষে (না থাকলে Page-এর) |
| **fixed**    | **Viewport**-এর সাপেক্ষে স্থির (Scroll করলেও একই জায়গায়)    |
| **sticky**   | Scroll-এর অবস্থান অনুযায়ী `relative` ↔ `fixed`               |

### Flexbox

**Definition:** **Flexbox** is a **one-dimensional** CSS layout model that arranges items in a row or a column and distributes space among them.

```css
.container {
  display: flex;
  flex-direction: row; /* Default: row (বাম→ডান) */
  justify-content: space-between; /* Main Axis বরাবর */
  align-items: center; /* Cross Axis বরাবর */
  flex-wrap: wrap;
  gap: 10px;
}
```

| Property (Container)  | কাজ                                                                                                  |
| --------------------- | ---------------------------------------------------------------------------------------------------- |
| `display: flex`       | Flex Container চালু করে                                                                              |
| **`flex-direction`**  | Main Axis-এর দিক: `row` (Default), `row-reverse`, `column`, `column-reverse`                         |
| **`justify-content`** | **Main Axis** বরাবর সাজানো (`flex-start`, `center`, `space-between`, `space-around`, `space-evenly`) |
| **`align-items`**     | **Cross Axis** বরাবর সাজানো (`stretch` Default, `center`, `flex-start`, `flex-end`)                  |
| `flex-wrap`           | Item এক লাইনে না ধরলে নতুন লাইনে যাবে কি না                                                          |
| `gap`                 | Item-এর মধ্যবর্তী ফাঁক                                                                               |

| Property (Item) | কাজ                                            |
| --------------- | ---------------------------------------------- |
| `flex-grow`     | বাড়তি জায়গা কতটা নেবে                        |
| `flex-shrink`   | জায়গা কম পড়লে কতটা ছোট হবে                   |
| `flex-basis`    | শুরুর আকার                                     |
| `align-self`    | একটি Item-এর জন্য আলাদা Cross-axis সারিবদ্ধকরণ |
| `order`         | Item-এর ক্রম বদলানো                            |

> **মূল ফাঁদ:** `row` Direction-এ Main Axis **আনুভূমিক**, Cross Axis **উল্লম্ব**। `flex-direction: column` দিলে **অক্ষ দুটি বদলে যায়**, তখন `justify-content` **উল্লম্ব**ভাবে কাজ করে।

**Flexbox vs Grid:**

| বৈশিষ্ট্য | **Flexbox**                          | **CSS Grid**                               |
| --------- | ------------------------------------ | ------------------------------------------ |
| মাত্রা    | **এক-মাত্রিক** (Row **অথবা** Column) | **দ্বি-মাত্রিক** (Row **ও** Column একসাথে) |
| উপযোগী    | Navigation Bar, Item-এর সারি         | সম্পূর্ণ Page Layout                       |
| Property  | `display: flex`                      | `display: grid`, `grid-template-columns`   |

### Responsive Web Design

**Definition:** **Responsive design** makes a web page render well on all screen sizes (desktop, tablet, mobile).

**মূল উপাদান:**

1. **Viewport Meta Tag:** `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
2. **Media Query:** নির্দিষ্ট শর্তে আলাদা CSS।
3. **Fluid Grid:** স্থির `px`-এর বদলে `%`/`fr`/`vw`।
4. **Flexible Image:** `max-width: 100%`।
5. **Mobile-first Approach:** আগে ছোট স্ক্রিনের Style, পরে `min-width` দিয়ে বড় স্ক্রিন।

```css
/* Mobile-first */
.card {
  width: 100%;
}

@media (min-width: 768px) {
  .card {
    width: 50%;
  }
}
@media (max-width: 480px) {
  body {
    font-size: 14px;
  }
}
```

**জনপ্রিয় CSS Framework:** **Bootstrap** (12-Column Grid System, Responsive), Tailwind CSS (Utility-first)।

**CSS3-এর উল্লেখযোগ্য বৈশিষ্ট্য:** `border-radius`, `box-shadow`, Gradient, `transition`, `animation` (`@keyframes`), `transform`, Media Query, Flexbox, Grid, **CSS Variables** (`--color: red`)। **Preprocessor:** Sass/SCSS, LESS।

## 4.3 Common Confusions & Exam Traps (Section 4)

| ফাঁদ                                 | সঠিক ধারণা                                       |
| ------------------------------------ | ------------------------------------------------ |
| HTML একটি Programming Language       | এটি **Markup Language**                          |
| `<!DOCTYPE>` একটি Tag                | এটি **Declaration**                              |
| `<link>` দিয়ে Hyperlink হয়         | Hyperlink = `<a>`; `<link>` Stylesheet সংযোগ     |
| `readonly` Field Submit হয় না       | `readonly` **Submit হয়**; `disabled` **হয় না** |
| ID একাধিক Element-এ দেওয়া যায়      | ID **Unique**; Class একাধিকে দেওয়া যায়         |
| Margin-এ Background রং থাকে          | Margin **স্বচ্ছ**; Padding-এ Background থাকে     |
| Padding ঋণাত্মক হতে পারে             | **পারে না**; Margin পারে                         |
| Box Model-এ `width` মানেই পূর্ণ আকার | Default `content-box`-এ শুধু Content-এর প্রস্থ   |
| `em` ও `rem` একই                     | `em` = Parent; `rem` = Root                      |
| `display:none` = `visibility:hidden` | প্রথমটি জায়গা নেয় না, দ্বিতীয়টি নেয়          |
| `justify-content` সবসময় আনুভূমিক    | **Main Axis** বরাবর; `column` দিলে উল্লম্ব       |
| Canvas = Vector                      | Canvas **Raster**; SVG **Vector**                |
| CSS3 একটি একক Version                | CSS3 আলাদা **Module**-এর সমষ্টি                  |

---

# Section 5: JavaScript

## 5.1 Topic Introduction

**Definition:** **JavaScript (JS)** is a high-level, interpreted (JIT-compiled), dynamically typed scripting language used to make web pages interactive.

**মূল তথ্য:**

- সৃষ্টিকর্তা: **Brendan Eich** (Netscape, **1995**); প্রথমে নাম **Mocha**, পরে **LiveScript**, শেষে **JavaScript**।
- Standard: **ECMAScript** (**ECMA-262**, **ECMA International**); **ES6 = ES2015** বড় সংস্করণ (`let`, `const`, Arrow Function, Class, Promise, Module)।
- **Java ও JavaScript সম্পূর্ণ আলাদা ভাষা** (শুধু নামের মিল)।
- Browser-এর Engine: **V8** (Chrome/Edge, Node.js), **SpiderMonkey** (Firefox), **JavaScriptCore** (Safari)।
- **Single-threaded**, **Event Loop**-ভিত্তিক অ্যাসিনক্রোনাস মডেল।
- **Case-sensitive** ভাষা।

**HTML-এ যুক্ত করার উপায়:**

```html
<script>
  alert("Inline/Internal");
</script>
<!-- Internal -->
<script src="app.js"></script>
<!-- External (সর্বোত্তম) -->
<script src="app.js" defer></script>
<!-- HTML Parse শেষে চলে, ক্রম বজায় রাখে -->
<script src="app.js" async></script>
<!-- ডাউনলোড হলেই চলে, ক্রম নিশ্চিত নয় -->
```

## 5.2 Basics

**Variable:**

| Keyword   | Scope                       | পুনঃঘোষণা | পুনঃনির্ধারণ |
| --------- | --------------------------- | :-------: | :----------: |
| **var**   | **Function** Scope; Hoisted |   সম্ভব   |    সম্ভব     |
| **let**   | **Block** Scope             |  **না**   |    সম্ভব     |
| **const** | **Block** Scope             |  **না**   |    **না**    |

> **Trap:** `const` Object/Array-এর **ভেতরের মান বদলানো যায়**; শুধু ভেরিয়েবলে **নতুন মান বসানো** যায় না।

**Data Type:**

- **Primitive (৭টি):** `string`, `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint`।
- **Non-primitive:** `object` (Array, Function ও Object-সহ)।

> **বিখ্যাত ফাঁদ:** `typeof null` → **"object"** (JavaScript-এর পুরোনো Bug, আজও বহাল)। `typeof undefined` → "undefined"।

**`==` বনাম `===`:**

- `==` শুধু **মান** তুলনা করে (Type Conversion করে): `5 == "5"` → **true**।
- `===` **মান ও Type** দুটোই তুলনা করে: `5 === "5"` → **false**।

**আউটপুট:** `console.log()` (Console-এ), `alert()` (পপআপ), `document.write()`, `element.innerHTML`।

**Comment:** `// এক লাইন`, `/* বহু লাইন */`।

```javascript
function add(a, b) {
  return a + b;
} // সাধারণ Function
const add2 = (a, b) => a + b; // Arrow Function (ES6)
```

## 5.3 DOM (Document Object Model)

**Definition:** The **DOM** is a programming interface that represents an HTML document as a **tree of objects (nodes)**, allowing scripts to read and modify content, structure and style.
**ব্যাখ্যা:** Browser HTML পড়ে একটি **Tree** বানায়; JavaScript সেই Tree-র যেকোনো অংশ বদলাতে পারে।

```
document
   └── html
        ├── head
        │    └── title
        │         └── "পাতার শিরোনাম" (Text Node)
        └── body
             ├── h1 ── "স্বাগতম"
             └── p  ── "অনুচ্ছেদ"
```

**Node-এর ধরন:** Document Node, **Element Node**, **Attribute Node**, **Text Node**, Comment Node।

**গুরুত্বপূর্ণ Method ও Property:**

| বিষয়              | উদাহরণ                                                             |
| ------------------ | ------------------------------------------------------------------ |
| ID দিয়ে খোঁজা     | `document.getElementById("id")`                                    |
| Class/Tag দিয়ে    | `getElementsByClassName()`, `getElementsByTagName()`               |
| CSS Selector দিয়ে | **`querySelector()`** (প্রথমটি), **`querySelectorAll()`** (সবগুলো) |
| তৈরি/যোগ/মোছা      | `createElement()`, `appendChild()`, `removeChild()`                |
| Attribute          | `setAttribute()`, `getAttribute()`                                 |
| কনটেন্ট            | `innerHTML` (HTML সহ), `textContent` (শুধু লেখা)                   |
| Style              | `element.style.color = "red"`                                      |
| Form মান           | `input.value`                                                      |

```javascript
document.getElementById("title").innerHTML = "নতুন শিরোনাম";
document.querySelector(".box").style.backgroundColor = "yellow";
```

**DOM বনাম BOM:**

| বৈশিষ্ট্য   | **DOM**                  | **BOM (Browser Object Model)**                          |
| ----------- | ------------------------ | ------------------------------------------------------- |
| বিষয়       | **Document**-এর কনটেন্ট  | **Browser** নিজে                                        |
| মূল Object  | `document`               | `window` (Global Object)                                |
| অন্তর্ভুক্ত | Element, Attribute, Text | `navigator`, `location`, `history`, `screen`, `alert()` |
| Standard    | W3C/WHATWG               | কোনো আনুষ্ঠানিক Standard নেই (Browser-ভিত্তিক)          |

> **সম্পর্ক:** `document` Object হলো `window` Object-এর **একটি অংশ**।

## 5.4 Events

**Definition:** An **event** is an action or occurrence (a click, a key press, a page load) that JavaScript can respond to.

| ধরন             | Event                                                     |
| --------------- | --------------------------------------------------------- |
| Mouse           | `click`, `dblclick`, `mouseover`, `mouseout`, `mousedown` |
| Keyboard        | `keydown`, `keyup`                                        |
| Form            | `submit`, `change`, `input`, `focus`, `blur`              |
| Document/Window | `load`, `DOMContentLoaded`, `resize`, `scroll`            |

```javascript
// ভালো অনুশীলন: addEventListener
btn.addEventListener("click", function (e) {
  e.preventDefault(); // Default আচরণ বন্ধ (যেমন Form Submit)
  e.stopPropagation(); // Event ওপরে ওঠা বন্ধ
});
```

**Event Handling-এর তিন উপায়:** Inline (`<button onclick="f()">`), DOM Property (`btn.onclick = f`), **`addEventListener()`** (সর্বোত্তম; একাধিক Handler বসানো যায়)।

**Event Bubbling বনাম Capturing:**

| বৈশিষ্ট্য   | **Bubbling** (Default)                        | **Capturing**                                |
| ----------- | --------------------------------------------- | -------------------------------------------- |
| দিক         | **ভেতর (Target) থেকে বাইরে** (Parent-এর দিকে) | **বাইরে (Root) থেকে ভেতরে** (Target-এর দিকে) |
| সক্রিয় করা | Default                                       | `addEventListener(type, fn, true)`           |

> **Event Delegation:** Bubbling-এর সুবিধা নিয়ে অনেক Child-এর বদলে **একটি Parent-এ** Listener বসানো।

## 5.5 AJAX

**Definition:** **AJAX (Asynchronous JavaScript And XML)** is a technique for exchanging data with a server **in the background** and updating parts of a page **without reloading the whole page**.

- শব্দটি চালু করেন **Jesse James Garrett** (2005)।
- সংযুক্ত প্রযুক্তি: HTML/CSS, **DOM**, JavaScript, **`XMLHttpRequest` (XHR)** অথবা **`fetch()` API**, এবং ডেটা ফরম্যাট (আজকাল প্রধানত **JSON**)।
- **সুবিধা:** Page Reload ছাড়াই আপডেট, কম Bandwidth, দ্রুত ও মসৃণ ব্যবহারকারী অভিজ্ঞতা। উদাহরণ: Google Search-এর Auto-suggest, Live Search, Facebook-এর Like, Google Maps-এর Scroll।
- **অসুবিধা:** Browser-এর Back Button/Bookmark জটিল হতে পারে, JavaScript বন্ধ থাকলে কাজ করে না, SEO-তে জটিলতা, **Same-Origin Policy**-র সীমাবদ্ধতা।

> **ফাঁদ:** নামে "XML" থাকলেও AJAX-এ **XML বাধ্যতামূলক নয়**; এখন **JSON-ই বেশি ব্যবহৃত**।

**XHR `readyState` মান:**

| মান   | অবস্থা                                             |
| ----- | -------------------------------------------------- |
| 0     | UNSENT                                             |
| 1     | OPENED                                             |
| 2     | HEADERS_RECEIVED                                   |
| 3     | LOADING                                            |
| **4** | **DONE** (সম্পূর্ণ; সাথে `status == 200` মানে সফল) |

```mermaid
sequenceDiagram
    participant B as Browser (JavaScript)
    participant S as Server
    B->>B: ঘটনা ঘটে (যেমন Button Click)
    B->>S: Asynchronous HTTP Request (fetch/XHR)
    Note over B: Page Reload হয় না, ব্যবহারকারী কাজ চালিয়ে যেতে পারে
    S-->>B: JSON/XML ডেটা
    B->>B: DOM আপডেট (শুধু প্রয়োজনীয় অংশ)
```

```javascript
fetch("/api/students")
  .then((res) => res.json()) // JSON → JavaScript Object
  .then((data) => console.log(data))
  .catch((err) => console.error(err));
```

**Synchronous বনাম Asynchronous:** Synchronous-এ একটি কাজ শেষ না হলে পরেরটি শুরু হয় না (Browser আটকে যেতে পারে); Asynchronous-এ অপেক্ষার সময় অন্য কাজ চলে। **Callback → Promise → `async/await`** অ্যাসিনক্রোনাস কোড লেখার ক্রমবিবর্তন।

**Same-Origin Policy ও CORS:** **Origin = Protocol + Domain + Port**; তিনটি একই হলে Same Origin। ভিন্ন Origin-এ Request সীমিত থাকে, **CORS** Server-এর `Access-Control-Allow-Origin` Header দিয়ে তা শিথিল করে।

## 5.6 JSON

**Definition:** **JSON (JavaScript Object Notation)** is a lightweight, text-based, language-independent data interchange format.

- জনপ্রিয় করেন **Douglas Crockford**; MIME Type: **`application/json`**; File Extension: `.json`।
- JavaScript Object Syntax থেকে উদ্ভূত, কিন্তু **সব ভাষায় ব্যবহৃত**।

```json
{
  "name": "Rahim",
  "age": 25,
  "isStudent": true,
  "courses": ["ICT", "DBMS"],
  "address": { "city": "Dhaka", "zip": null }
}
```

**JSON-এর কঠোর নিয়ম:**

| নিয়ম       | বিবরণ                                              |
| ----------- | -------------------------------------------------- |
| Key         | অবশ্যই **Double Quote**-এ String (`"name"`)        |
| String      | **Double Quote** (Single Quote **অবৈধ**)           |
| মান-এর ধরন  | string, number, boolean, null, object, array       |
| **নিষিদ্ধ** | Comment, **Trailing Comma**, `undefined`, Function |

**Method:**

| Method                    | কাজ                                 |
| ------------------------- | ----------------------------------- |
| **`JSON.parse(str)`**     | JSON **String → JavaScript Object** |
| **`JSON.stringify(obj)`** | JavaScript **Object → JSON String** |

> **JSON বনাম JS Object:** JS Object-এ Key-এ Quote না দিলেও চলে (`{name: "A"}`), Single Quote চলে, Function রাখা যায়; **JSON-এ এসবের কিছুই চলে না**।

## 5.7 Client-side বনাম Server-side Scripting

| বৈশিষ্ট্য       | **Client-side**                               | **Server-side**                                          |
| --------------- | --------------------------------------------- | -------------------------------------------------------- |
| চলে কোথায়      | **ব্যবহারকারীর Browser**-এ                    | **Web Server**-এ                                         |
| Code দেখা যায়  | **হ্যাঁ** (View Source/DevTools)              | **না** (শুধু ফলাফল HTML যায়)                            |
| Database Access | **সরাসরি নেই**                                | **আছে**                                                  |
| কাজ             | UI, Interactivity, Form Validation, Animation | Authentication, Database, Business Logic, Session        |
| গতি             | Network Round-trip ছাড়া দ্রুত Response       | Server ও Network-এর উপর নির্ভর                           |
| Server-এর বোঝা  | কম (কাজ Client-এ)                             | বেশি                                                     |
| নিরাপত্তা       | কম (পরিবর্তন/এড়ানো যায়)                     | বেশি                                                     |
| ভাষা            | **JavaScript**, HTML, CSS                     | PHP, Python, Java (JSP), C# (ASP.NET), **Node.js**, Ruby |

> **ফাঁদ ১:** "JavaScript = Client-side only" **সবসময় সঠিক নয়**; **Node.js** দিয়ে JavaScript **Server-sideও** চলে।
> **ফাঁদ ২:** Client-side Validation **এড়ানো যায়** (JavaScript বন্ধ করে বা সরাসরি Request পাঠিয়ে)। তাই **Server-side Validation সবসময় বাধ্যতামূলক**। Client-side Validation শুধু ব্যবহারকারীর সুবিধার জন্য।
> **ফাঁদ ৩:** HTML ও CSS **Scripting Language নয়** (Markup/Style Sheet Language)।

**ব্যাংকিং প্রেক্ষাপট:** Internet Banking-এ পাসওয়ার্ডের Format যাচাই Browser-এ (Client-side) করা যায়, কিন্তু **লগইন যাচাই, Balance দেখা ও লেনদেন** অবশ্যই Server-side-এ হয়।

## 5.8 Common Confusions & Exam Traps (Section 5)

| ফাঁদ                               | সঠিক ধারণা                         |
| ---------------------------------- | ---------------------------------- |
| Java = JavaScript                  | সম্পূর্ণ আলাদা ভাষা                |
| `typeof null` = "null"             | **"object"**                       |
| `==` ও `===` একই                   | `===` Type-ও মেলায়                |
| `const` Object অপরিবর্তনীয়        | ভেতরের মান বদলানো যায়             |
| AJAX মানেই XML                     | JSON এখন বেশি; XML বাধ্যতামূলক নয় |
| AJAX Page Reload করে               | **Reload করে না**                  |
| Event ওপর থেকে নিচে ওঠে (Bubbling) | Bubbling = **ভেতর থেকে বাইরে**     |
| JSON-এ Single Quote চলে            | **চলে না**                         |
| JSON-এ Comment/Trailing Comma চলে  | **চলে না**                         |
| DOM = BOM                          | DOM = Document; BOM = Browser      |
| Client-side Validation যথেষ্ট      | Server-side **বাধ্যতামূলক**        |

---

# Section 6: Server-side Technologies

## 6.1 Web Request-এর প্রবাহ

```mermaid
flowchart LR
    A["Browser (Client)"] -->|"1. HTTP Request"| B["Web Server<br/>Apache / Nginx / IIS"]
    B -->|"2. Static হলে সরাসরি File"| A
    B -->|"3. Dynamic হলে Script/App চালু"| C["Application Server / Script Engine<br/>PHP, Node.js, ASP.NET, JSP"]
    C -->|"4. Query"| D[("Database")]
    D -->|"5. Result"| C
    C -->|"6. Generated HTML/JSON"| B
    B -->|"7. HTTP Response"| A
```

**Static বনাম Dynamic Website:**

| বৈশিষ্ট্য | **Static**           | **Dynamic**                                |
| --------- | -------------------- | ------------------------------------------ |
| কনটেন্ট   | স্থির (প্রতিবার একই) | **Request/ব্যবহারকারী অনুযায়ী বদলায়**    |
| প্রযুক্তি | HTML, CSS (±JS)      | Server-side Script + Database              |
| উদাহরণ    | সরল পরিচিতি পাতা     | Internet Banking, E-commerce, Social Media |

## 6.2 PHP

- পূর্ণরূপ: **PHP: Hypertext Preprocessor** (**Recursive Acronym**); মূলত নাম ছিল **Personal Home Page**।
- সৃষ্টিকর্তা: **Rasmus Lerdorf** (**1994–95**)।
- **Open-source**, Server-side, **Interpreted**, HTML-এর ভেতরে Embed করা যায়; File Extension **`.php`**।
- ভেরিয়েবল **`$` দিয়ে শুরু** (`$name`); **Dynamically/Weakly typed**।
- মূল Superglobal: `$_GET`, `$_POST`, `$_SESSION`, `$_COOKIE`, `$_SERVER`, `$_FILES`।
- জনপ্রিয় Framework: **Laravel**, CodeIgniter, Symfony; জনপ্রিয় CMS: **WordPress** (PHP-ভিত্তিক)।
- সাধারণত **LAMP/XAMPP** Stack-এর অংশ।

```php
<?php
$name = "Rahim";
echo "স্বাগতম, " . $name;
?>
```

> **ফাঁদ:** PHP Code **Server-এ চলে**; ব্রাউজারে শুধু তার **আউটপুট (HTML)** যায়, PHP Code ব্যবহারকারী দেখতে পায় না।

## 6.3 Node.js

- **JavaScript Runtime Environment**, যা **Chrome V8 Engine**-এর ওপর তৈরি; **Ryan Dahl** (**2009**)।
- Browser-এর বাইরে (Server-এ) JavaScript চালানো যায়।
- **Event-driven, Non-blocking I/O, Single-threaded Event Loop** মডেল।
- Package Manager: **npm**; জনপ্রিয় Framework: **Express.js**।
- **উপযোগী:** Real-time App (Chat, Live Notification), API Server, **I/O-নিবিড়** কাজ।
- **দুর্বলতা:** **CPU-নিবিড়** ভারী গণনা (একক Thread আটকে যেতে পারে)।

> **ফাঁদ:** Node.js কোনো **ভাষা বা Framework নয়**; এটি একটি **Runtime Environment**।

## 6.4 ASP.NET

- **Microsoft**-এর Server-side Web Framework (**2002**, .NET Framework-এর অংশ হিসেবে)।
- ভাষা: **C#**, VB.NET; **Compiled**।
- File Extension: `.aspx` (Web Forms), `.cshtml` (Razor)।
- মডেল: Web Forms, **MVC**, **Web API**, Razor Pages।
- **ASP.NET Core** (2016): **Cross-platform** (Windows/Linux/macOS), Open-source, **Kestrel** Web Server; পুরোনো ASP.NET সাধারণত **Windows + IIS**-ভিত্তিক।
- **Classic ASP** ছিল পূর্বসূরি (VBScript-ভিত্তিক, Interpreted)।

## 6.5 JSP (JavaServer Pages)

- Java-ভিত্তিক Server-side প্রযুক্তি (**Sun Microsystems**-এর, **1999**; এখন Jakarta EE-র অংশ)।
- Java Code HTML-এ Embed করা যায়; File Extension **`.jsp`**।
- **JSP প্রথমবার Request-এ Servlet-এ রূপান্তরিত (Translate) ও Compile হয়**, তারপর চলে।
- চলে **Servlet Container/Web Container**-এ (যেমন **Apache Tomcat**, Jetty)।
- **Platform-independent** (JVM-এর কারণে); Tag Library: **JSTL**; Expression Language: **EL**।
- **Servlet বনাম JSP:** Servlet = Java Code-এর ভেতর HTML (Logic-প্রধান); JSP = HTML-এর ভেতর Java (**Presentation-প্রধান**)।

### PHP, Node.js, ASP.NET, JSP তুলনা

| বৈশিষ্ট্য      | **PHP**                      | **Node.js**                   | **ASP.NET**                       | **JSP**                          |
| -------------- | ---------------------------- | ----------------------------- | --------------------------------- | -------------------------------- |
| ভাষা           | PHP                          | **JavaScript**                | **C#**, VB.NET                    | **Java**                         |
| উদ্ভাবক/মালিক  | Rasmus Lerdorf (Open-source) | Ryan Dahl (OpenJS Foundation) | **Microsoft**                     | Sun → Oracle (Jakarta EE)        |
| ধরন            | Scripting Language           | **Runtime Environment**       | Framework                         | Technology/Specification         |
| Execution      | Interpreted                  | V8 (JIT)                      | **Compiled**                      | Servlet-এ Compile                |
| সাধারণ Server  | Apache/Nginx                 | নিজেই Server তৈরি (Express)   | **IIS** / Kestrel                 | **Tomcat**                       |
| Extension      | `.php`                       | `.js`                         | `.aspx`, `.cshtml`                | `.jsp`                           |
| জনপ্রিয় Stack | **LAMP**                     | **MEAN/MERN**                 | .NET + SQL Server                 | Java EE/Spring                   |
| মূল বৈশিষ্ট্য  | সহজ, সস্তা, ব্যাপক Hosting   | **Non-blocking, Real-time**   | নিরাপদ, Enterprise, Visual Studio | Platform-independent, Enterprise |

**অন্যান্য প্রযুক্তি:** Python (**Django**, Flask), Ruby (**Ruby on Rails**), Java (**Spring**), Go।

## 6.6 Web Server

**Definition:** A **web server** is software (and the hardware running it) that accepts HTTP requests from clients and responds with web content, mainly **static** files (HTML, CSS, images, JS).
**ব্যাখ্যা:** Browser-এর অনুরোধ গ্রহণ করে ফাইল বা ফলাফল ফেরত দেয়।

| Web Server                              | বৈশিষ্ট্য                                                                                                                                                                                                                                                 |
| --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Apache HTTP Server**                  | **Apache Software Foundation** (**1995**); **Open-source**, **Cross-platform**; **Module-ভিত্তিক** (mod_php, mod_rewrite); **`.htaccess`** দিয়ে Directory-ভিত্তিক কনফিগারেশন; Process/Thread-ভিত্তিক (MPM: prefork, worker, event); Config: `httpd.conf` |
| **Nginx** ("engine-x")                  | **Igor Sysoev** (**2004**); **Event-driven, Asynchronous** স্থাপত্য; **কম Memory-তে হাজার হাজার সংযোগ** (C10K সমস্যার সমাধান); **Reverse Proxy, Load Balancer, Cache** হিসেবেও জনপ্রিয়; Config: `nginx.conf`                                             |
| **IIS** (Internet Information Services) | **Microsoft**; **শুধু Windows**; **ASP.NET**-এর সাথে ঘনিষ্ঠ; GUI ব্যবস্থাপনা (IIS Manager); Default Root: `C:\inetpub\wwwroot`                                                                                                                            |
| অন্যান্য                                | LiteSpeed, **Caddy** (স্বয়ংক্রিয় HTTPS), Lighttpd, Apache Tomcat                                                                                                                                                                                        |

### Apache বনাম Nginx বনাম IIS

| বৈশিষ্ট্য                         | **Apache**             | **Nginx**                             | **IIS**                    |
| --------------------------------- | ---------------------- | ------------------------------------- | -------------------------- |
| Platform                          | Cross-platform         | Cross-platform (মূলত Linux/Unix)      | **শুধু Windows**           |
| মডেল                              | Process/Thread-ভিত্তিক | **Event-driven**                      | Windows-integrated         |
| Static Content ও উচ্চ Concurrency | ভালো                   | **অসাধারণ**                           | ভালো                       |
| `.htaccess`                       | **সমর্থন করে**         | **করে না**                            | নেই (`web.config` ব্যবহৃত) |
| লাইসেন্স                          | Open-source            | Open-source (+ Commercial Nginx Plus) | Windows Server-এর সাথে     |
| উপযোগী                            | সাধারণ Hosting, নমনীয় | High-traffic, Reverse Proxy           | ASP.NET Application        |

> **ফাঁদ:** Nginx Cross-platform; **IIS-ই** শুধু Windows-এ চলে। `.htaccess` **Apache-এর** বৈশিষ্ট্য।

## 6.7 Application Server

**Definition:** An **application server** hosts and runs **business logic** and provides services (transactions, security, connection pooling, messaging) to applications, usually generating **dynamic** content.

**উদাহরণ:** **Apache Tomcat**, **JBoss/WildFly**, **GlassFish**, Oracle **WebLogic**, IBM **WebSphere**; .NET-এর ক্ষেত্রে **IIS + ASP.NET Runtime**; Node.js নিজেই Application Server হিসেবে কাজ করে।

### Web Server বনাম Application Server

| বৈশিষ্ট্য | **Web Server**            | **Application Server**                                |
| --------- | ------------------------- | ----------------------------------------------------- |
| মূল কাজ   | **Static** কনটেন্ট সরবরাহ | **Dynamic** কনটেন্ট/Business Logic চালানো             |
| Protocol  | মূলত **HTTP/HTTPS**       | HTTP ছাড়াও RMI, JMS ইত্যাদি                          |
| সেবা      | সরল                       | Transaction, Security, Connection Pooling, Clustering |
| উদাহরণ    | Apache, Nginx, IIS        | Tomcat, JBoss, WebLogic, WebSphere                    |
| ওজন       | হালকা                     | তুলনামূলক ভারী                                        |

> ⚠️ **মতভেদ:** **Apache Tomcat**-কে কেউ **Servlet/Web Container** বলে (শুধু Servlet ও JSP চালায়, পূর্ণ Java EE নয়), কেউ সহজভাবে **Application Server** বলে। প্রশ্নে Context দেখে উত্তর দিন। বাস্তবে Web ও Application Server-এর সীমারেখা ঝাপসা; আধুনিক Server দুটোর কাজই করতে পারে।

**সাধারণ ব্যবহার (Reverse Proxy কাঠামো):** Browser → **Nginx** (Static ফাইল, Load Balancing, HTTPS) → **Application Server** (Dynamic Logic) → Database।

## 6.8 জনপ্রিয় Web Stack

| Stack     | উপাদান                                                                                              |
| --------- | --------------------------------------------------------------------------------------------------- |
| **LAMP**  | **L**inux + **A**pache + **M**ySQL + **P**HP (বা Perl/Python)                                       |
| **LEMP**  | Linux + **E**ngine-x (Nginx) + MySQL + PHP                                                          |
| **WAMP**  | **W**indows + Apache + MySQL + PHP                                                                  |
| **XAMPP** | Cross-platform + Apache + MariaDB + PHP + Perl (**স্থানীয় ডেভেলপমেন্টের** জন্য বিনামূল্যে প্যাকেজ) |
| **MEAN**  | **M**ongoDB + **E**xpress.js + **A**ngular + **N**ode.js                                            |
| **MERN**  | MongoDB + Express.js + **R**eact + Node.js                                                          |

## 6.9 Common Confusions & Exam Traps (Section 6)

| ফাঁদ                               | সঠিক ধারণা                                                           |
| ---------------------------------- | -------------------------------------------------------------------- |
| PHP = Personal Home Page (বর্তমান) | মূল নাম; এখন **PHP: Hypertext Preprocessor**                         |
| Node.js একটি ভাষা/Framework        | **Runtime Environment**                                              |
| Node.js CPU-ভারী কাজে সেরা         | **I/O-নিবিড়** কাজে ভালো; CPU-ভারী কাজে দুর্বল                       |
| ASP.NET শুধু Windows-এ চলে         | **ASP.NET Core** Cross-platform                                      |
| IIS Cross-platform                 | **শুধু Windows**                                                     |
| `.htaccess` Nginx-এ কাজ করে        | **Apache**-এর বৈশিষ্ট্য                                              |
| Web Server = Application Server    | Web Server **Static**; Application Server **Dynamic/Business Logic** |
| JSP সরাসরি Browser-এ চলে           | Server-এ **Servlet-এ Compile** হয়ে চলে                              |
| XAMPP Production Server            | মূলত **স্থানীয় ডেভেলপমেন্ট/পরীক্ষার** জন্য                          |
| LAMP-এর "A" = Apache Tomcat        | "A" = **Apache HTTP Server**                                         |

---

# Section 7: Web Services ও APIs

## 7.1 API ও Web Service

**Definition:** An **API (Application Programming Interface)** is a set of rules and contracts that lets one software component talk to another.
**ব্যাখ্যা:** রেস্টুরেন্টের ওয়েটারের মতো: আপনি (Client) মেনু থেকে অর্ডার দেন, ওয়েটার (API) রান্নাঘরে (Server) পৌঁছে দেয় ও খাবার ফেরত আনে; রান্নাঘরের ভেতরের ব্যাপার জানতে হয় না।

**Web Service:** A software system supporting **interoperable machine-to-machine interaction over a network**.

> **সম্পর্ক ও ফাঁদ:** **সব Web Service-ই API, কিন্তু সব API Web Service নয়।** Web Service-এ **Network** লাগে; API Local Library বা OS-ও হতে পারে (যেমন Java API)।

**API-র ধরন (প্রবেশাধিকার অনুযায়ী):** Public/Open API, Partner API, Private/Internal API।

**API নিরাপত্তা:** **API Key**, **Basic Authentication**, **OAuth 2.0** (Authorization Framework), **JWT (JSON Web Token)**, Rate Limiting, **HTTPS**।

**সহায়ক টুল:** **Postman** (API পরীক্ষা), **Swagger/OpenAPI** (API ডকুমেন্টেশন ও স্পেসিফিকেশন)।

## 7.2 REST

**Definition:** **REST (Representational State Transfer)** is an **architectural style** for designing networked applications, introduced by **Roy Fielding** in his doctoral dissertation (**2000**).

> **ফাঁদ:** REST একটি **Architectural Style/নির্দেশিকা**; এটি **Protocol বা Standard নয়**। যে API এই নীতি মানে তাকে **RESTful API** বলে।

**REST-এর ৬টি Constraint (শর্ত):**

| Constraint                      | অর্থ                                                                                                         |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Client-Server**               | UI ও ডেটা সংরক্ষণ আলাদা                                                                                      |
| **Stateless**                   | **প্রতিটি Request স্বয়ংসম্পূর্ণ**; Server আগের Request মনে রাখে না                                          |
| **Cacheable**                   | Response Cache-যোগ্য কি না তা বলে দেওয়া থাকে                                                                |
| **Uniform Interface**           | Resource URI দিয়ে শনাক্ত, Representation (JSON/XML) দিয়ে নিয়ন্ত্রণ, Self-descriptive Message, **HATEOAS** |
| **Layered System**              | Client জানে না সে সরাসরি Server না Proxy/Gateway-র সাথে কথা বলছে                                             |
| **Code on Demand** (**ঐচ্ছিক**) | Server চাইলে Client-কে Executable Code (যেমন JS) পাঠাতে পারে                                                 |

**মূল ধারণা:**

- **Resource** (বিষয়) **URI** দিয়ে চিহ্নিত; URI-তে **Noun (বিশেষ্য)** ব্যবহৃত হয়, **Verb নয়**।
- **HTTP Method** ক্রিয়া নির্ধারণ করে (Part 1-এর Safe/Idempotent ধারণা প্রযোজ্য)।
- **Representation:** সাধারণত **JSON** (XML, HTML-ও সম্ভব)।

**CRUD ও HTTP Method:**

| CRUD       | HTTP Method                         | উদাহরণ                   |
| ---------- | ----------------------------------- | ------------------------ |
| **C**reate | **POST**                            | `POST /api/students`     |
| **R**ead   | **GET**                             | `GET /api/students/5`    |
| **U**pdate | **PUT** (পূর্ণ) / **PATCH** (আংশিক) | `PUT /api/students/5`    |
| **D**elete | **DELETE**                          | `DELETE /api/students/5` |

```
GET    /api/students        → সব শিক্ষার্থীর তালিকা          (200 OK)
GET    /api/students/5      → ID 5 এর শিক্ষার্থী              (200 OK / 404 Not Found)
POST   /api/students        → নতুন শিক্ষার্থী তৈরি            (201 Created)
PUT    /api/students/5      → সম্পূর্ণ তথ্য প্রতিস্থাপন       (200 OK / 204 No Content)
PATCH  /api/students/5      → আংশিক তথ্য পরিবর্তন             (200 OK)
DELETE /api/students/5      → মুছে ফেলা                       (204 No Content)
```

> **ভালো নকশা বনাম খারাপ:** `GET /api/students` ✅ বনাম `GET /api/getAllStudents` ❌ (URI-তে Verb)।

## 7.3 SOAP

**Definition:** **SOAP** is a **protocol** for exchanging structured information in web services, using **XML**.

- মূলত "**Simple Object Access Protocol**" নামে পরিচিত; ⚠️ SOAP 1.2 (W3C, 2003) থেকে এটিকে আর সংক্ষিপ্তরূপ ধরা হয় না, তবে পরীক্ষায় পুরোনো পূর্ণরূপই প্রচলিত।
- **শুধু XML** ফরম্যাট ব্যবহার করে।
- Transport: সাধারণত **HTTP (সাধারণত POST)**, তবে **SMTP, TCP**-ও সম্ভব (Transport-নিরপেক্ষ)।
- **WSDL** (Web Services Description Language): XML-ভিত্তিক, সার্ভিসের **বর্ণনা/Contract**। **UDDI**: সার্ভিস Registry/Directory (বর্তমানে প্রায় অপ্রচলিত)।
- **WS-Security** দিয়ে Message-স্তরের নিরাপত্তা; **ACID/Transaction ও Reliable Messaging** সমর্থন।
- **ব্যবহার:** Enterprise, **ব্যাংকিং/আর্থিক ও পুরোনো (Legacy) সিস্টেম**, যেখানে কঠোর Contract ও নিরাপত্তা দরকার।

**SOAP Message-এর কাঠামো:**

```xml
<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope">
    <soap:Header>   <!-- ঐচ্ছিক: Authentication, Transaction তথ্য -->
    </soap:Header>
    <soap:Body>     <!-- বাধ্যতামূলক: আসল অনুরোধ/উত্তর -->
        <getBalance><accountNo>1001</accountNo></getBalance>
    </soap:Body>
    <!-- ত্রুটি হলে: <soap:Fault> (Body-র ভেতরে) -->
</soap:Envelope>
```

| অংশ          |   বাধ্যতামূলক?    |
| ------------ | :---------------: |
| **Envelope** | ✅ (Root Element) |
| **Header**   |     ❌ ঐচ্ছিক     |
| **Body**     |        ✅         |
| **Fault**    | ❌ (ত্রুটির সময়) |

## 7.4 GraphQL

**Definition:** **GraphQL** is a **query language for APIs** and a runtime for fulfilling those queries, where the **client specifies exactly the data it needs**.

- তৈরি করে **Facebook** (অভ্যন্তরীণভাবে ~2012, **Open-source 2015**)।
- সাধারণত **একটি Single Endpoint** (যেমন `/graphql`), প্রায়শই **POST** Request।
- **Strongly typed Schema**; **Introspection** (Schema নিজেই জিজ্ঞাসা করা যায়)।
- **সমাধান করে:** **Over-fetching** (দরকারের বেশি ডেটা আসা) ও **Under-fetching** (একাধিক Request লাগা)।
- **তিন ধরনের Operation:** **Query** (পড়া), **Mutation** (লেখা/পরিবর্তন), **Subscription** (Real-time আপডেট)।
- **সীমাবদ্ধতা:** HTTP Caching REST-এর চেয়ে জটিল, জটিল Query Server-এ চাপ ফেলতে পারে, শেখার ঢাল।

```graphql
query {
  student(id: 5) {
    name
    department
  }
}
```

→ শুধু `name` ও `department` ফেরত আসে, বাকি ফিল্ড নয়।

### REST বনাম SOAP বনাম GraphQL

| বৈশিষ্ট্য           | **REST**                          | **SOAP**                     | **GraphQL**                    |
| ------------------- | --------------------------------- | ---------------------------- | ------------------------------ |
| ধরন                 | **Architectural Style**           | **Protocol**                 | **Query Language + Runtime**   |
| ডেটা ফরম্যাট        | JSON (প্রধান), XML, HTML          | **শুধু XML**                 | **JSON** (Response)            |
| Endpoint            | **একাধিক** (Resource-ভিত্তিক URI) | সাধারণত একটি                 | **একটি**                       |
| Contract            | ঐচ্ছিক (OpenAPI)                  | **কঠোর (WSDL)**              | **Strongly typed Schema**      |
| Caching             | **সহজ** (HTTP Caching)            | কঠিন                         | কঠিন/জটিল                      |
| ওজন/গতি             | হালকা, দ্রুত                      | **ভারী, ধীর**                | মাঝারি; ডেটা কম আসে            |
| Over/Under-fetching | **হতে পারে**                      | হতে পারে                     | **এড়ানো যায়**                |
| নিরাপত্তা           | HTTPS, OAuth                      | **WS-Security** (বিল্ট-ইন)   | HTTPS, OAuth                   |
| উপযোগী              | সাধারণ Web/Mobile API             | Enterprise, ব্যাংকিং, Legacy | জটিল সম্পর্কযুক্ত ডেটা, Mobile |

**অন্যান্য:** **gRPC** (Google; **HTTP/2** ও **Protocol Buffers**; দ্রুত; Microservice-এর অভ্যন্তরীণ যোগাযোগে জনপ্রিয়), **WebSocket** (দ্বিমুখী Real-time)।

## 7.5 XML বনাম JSON

**XML (eXtensible Markup Language):** W3C Recommendation (**1998**); Tag-ভিত্তিক; **নিজের Tag নিজে তৈরি** করা যায় (Predefined Tag নেই)।

**একই ডেটা দুই ফরম্যাটে:**

```xml
<student>
    <name>Rahim</name>
    <age>25</age>
    <courses>
        <course>ICT</course>
        <course>DBMS</course>
    </courses>
</student>
```

```json
{
  "name": "Rahim",
  "age": 25,
  "courses": ["ICT", "DBMS"]
}
```

| বৈশিষ্ট্য           | **XML**                                       | **JSON**                                        |
| ------------------- | --------------------------------------------- | ----------------------------------------------- |
| পূর্ণরূপ            | eXtensible Markup Language                    | JavaScript Object Notation                      |
| গঠন                 | **Tag**-ভিত্তিক                               | **Key-Value** জোড়া                             |
| Verbosity           | **বেশি** (Open ও Closing Tag)                 | **কম**, হালকা                                   |
| Array সমর্থন        | সরাসরি নেই (পুনরাবৃত্ত Element)               | **সরাসরি আছে**                                  |
| Comment             | **আছে** (`<!-- -->`)                          | **নেই**                                         |
| Attribute/Namespace | **আছে**                                       | নেই                                             |
| Schema              | **XSD**, DTD                                  | JSON Schema (ঐচ্ছিক)                            |
| Data Type           | সব Text (Schema দিয়ে নির্ধারণ)               | **নিজস্ব Type** (string, number, boolean, null) |
| পার্সিং             | তুলনামূলক জটিল (DOM/SAX Parser)               | **সহজ** (JS-এ `JSON.parse`)                     |
| গতি/আকার            | ধীর, বড়                                      | **দ্রুত, ছোট**                                  |
| Case Sensitivity    | **Case-sensitive**                            | Case-sensitive                                  |
| ব্যবহার             | SOAP, Config, Document-কেন্দ্রিক ডেটা, Legacy | **REST API**, Web/Mobile, Config                |

**XML-এর কঠোর নিয়ম (Well-formed):** একটি **Root Element** থাকতেই হবে; **প্রতিটি Tag বন্ধ করতে হবে**; Tag **Properly Nested** হতে হবে; Attribute-এর মান Quote-এ; Tag **Case-sensitive** (`<A>` ≠ `<a>`)।

> **ফাঁদ:** XML-এর Tag **পূর্বনির্ধারিত নয়** (HTML-এর মতো নয়); "Extensible" মানে নিজের Tag বানানো যায়।

## 7.6 Microservices

**Definition:** **Microservices** is an architectural style that structures an application as a collection of **small, independent, loosely coupled services**, each built around a business capability, deployed independently and communicating via lightweight APIs.

**বৈশিষ্ট্য:**

- প্রতিটি Service **নির্দিষ্ট একটি ব্যবসায়িক কাজ** করে (যেমন User, Payment, Order, Notification)।
- **স্বাধীনভাবে Deploy ও Scale** করা যায়; প্রতিটির **নিজস্ব Database** থাকা সাধারণ নিয়ম।
- যোগাযোগ: **REST/gRPC (Synchronous)** বা **Message Queue (Asynchronous)**।
- প্রতিটি Service ভিন্ন প্রযুক্তি/ভাষায় লেখা যায় (**Polyglot**)।
- সহায়ক ধারণা: **API Gateway** (একক প্রবেশদ্বার), **Service Discovery**, **Docker/Container**, **Kubernetes**, **Circuit Breaker**।

### Monolithic বনাম Microservices

| বৈশিষ্ট্য       | **Monolithic**                 | **Microservices**                                      |
| --------------- | ------------------------------ | ------------------------------------------------------ |
| গঠন             | **একটি একক** Deployable Unit   | **অনেক ছোট** স্বাধীন Service                           |
| Deploy          | পুরোটা একসাথে                  | **প্রতিটি আলাদাভাবে**                                  |
| Scaling         | পুরো Application-কে Scale      | **প্রয়োজনীয় Service-কে** Scale                       |
| Database        | সাধারণত একটি Shared            | সাধারণত **Service-প্রতি একটি**                         |
| Fault Isolation | কম (একটি ত্রুটি সব ফেলতে পারে) | **ভালো** (একটি Service ব্যর্থ হলেও অন্যগুলো চলতে পারে) |
| প্রযুক্তি       | সাধারণত একক Stack              | **ভিন্ন ভিন্ন** Stack সম্ভব                            |
| জটিলতা          | শুরুতে **সরল**                 | **বেশি** (Distributed System)                          |
| উপযোগী          | ছোট/সরল প্রকল্প                | বড়, জটিল, দ্রুত বর্ধনশীল সিস্টেম                      |

**Microservices-এর অসুবিধা:** Distributed Data Consistency কঠিন, **Network Latency**, Monitoring/Debugging জটিল, Deployment ও অপারেশনাল খরচ বেশি।

> **SOA বনাম Microservices:** **SOA (Service-Oriented Architecture)** Microservices-এর পূর্বসূরি; SOA-তে সাধারণত **ভারী, Enterprise-স্তরের Service ও ESB**, Microservices-এ **ছোট, স্বাধীন, হালকা Service**। ⚠️ দুটির সীমারেখা নিয়ে বিভিন্ন সূত্রে মতভেদ আছে।

## 7.7 Middleware

**Definition:** **Middleware** is software that sits **between** the operating system and applications, or between distributed components, to enable communication and data management among them.
**ব্যাখ্যা:** একে "**Software Glue**" বলা হয়: ভিন্ন ভিন্ন সিস্টেমকে একে অপরের সাথে কথা বলতে দেয়।

| ধরন                                   | উদাহরণ                                                               |
| ------------------------------------- | -------------------------------------------------------------------- |
| **Message-Oriented Middleware (MOM)** | RabbitMQ, ActiveMQ, IBM MQ; (Apache Kafka: Event Streaming Platform) |
| **RPC Middleware**                    | gRPC, Java RMI                                                       |
| **Database Middleware**               | **ODBC, JDBC**                                                       |
| **Object Request Broker**             | CORBA                                                                |
| **Transaction Processing Monitor**    | CICS, Tuxedo                                                         |
| **Application Server Middleware**     | Tomcat, JBoss, WebLogic                                              |
| **ESB (Enterprise Service Bus)**      | Mule, WSO2 (বিভিন্ন Application সংযোগকারী কেন্দ্রীয় Bus)            |
| **API Gateway**                       | Kong, AWS API Gateway (Request Routing, Auth, Rate Limiting)         |

**সুবিধা:** ভিন্ন Platform/ভাষার সিস্টেমের মধ্যে যোগাযোগ, জটিলতা আড়াল করা, নিরাপত্তা/Transaction/Messaging সেবা, Scalability।

**ব্যাংকিং প্রেক্ষাপট:** ব্যাংকে ATM, POS, Internet Banking, Mobile Banking ও **Core Banking** সিস্টেমের মধ্যে যোগাযোগে সাধারণত **Middleware/Integration Layer (ESB, Message Queue, API Gateway)** ব্যবহৃত হয়। দেশের আন্তঃব্যাংক লেনদেনে **NPSB** (National Payment Switch Bangladesh), **BEFTN, RTGS** এবং MFS (যেমন bKash, Nagad)-এর Merchant/Payment API-ও এই ধরনের Integration-এর উদাহরণ। (প্রতিটি সিস্টেমের নির্দিষ্ট Technical Architecture সম্পর্কে — **নিশ্চিত নই**।)

## 7.8 Common Confusions & Exam Traps (Section 7)

| ফাঁদ                                  | সঠিক ধারণা                                     |
| ------------------------------------- | ---------------------------------------------- |
| সব API = Web Service                  | সব Web Service API, কিন্তু উল্টোটা নয়         |
| REST একটি Protocol                    | **Architectural Style**                        |
| REST শুধু JSON/XML-এর যেকোনো একটি     | JSON, XML, HTML সবই সম্ভব (JSON জনপ্রিয়তম)    |
| REST Stateful                         | **Stateless** (প্রতিটি Request স্বয়ংসম্পূর্ণ) |
| SOAP JSON-ও ব্যবহার করে               | SOAP **শুধু XML**                              |
| SOAP Protocol নয়                     | SOAP একটি **Protocol** (REST Style)            |
| GraphQL-এ অনেক Endpoint               | সাধারণত **একটি** Endpoint                      |
| GraphQL একটি Database                 | এটি API-র **Query Language**                   |
| Microservices সবসময় ভালো             | জটিলতা ও খরচ বেশি; ছোট প্রকল্পে Monolith ভালো  |
| Microservices-এ Shared DB বাধ্যতামূলক | সাধারণত **Service-প্রতি আলাদা DB**             |
| XML-এর Tag পূর্বনির্ধারিত             | **নিজে তৈরি** করা যায়                         |
| JSON-এ Comment আছে                    | **নেই** (XML-এ আছে)                            |
| Middleware শুধু Database সংক্রান্ত    | বহু ধরনের (MOM, RPC, ESB, API Gateway...)      |

---

# Section 8: Important MCQs (২০টি)

> **বণ্টন:** Easy ৬, Medium ৮, Tricky ৬ | উত্তর-বণ্টন: ক-৫, খ-৫, গ-৫, ঘ-৫

### প্রশ্ন ১ 🟢 (Easy)

HTML-এর পূর্ণরূপ কী?

- ক) HyperText Machine Language
- খ) HyperLink Text Markup Language
- গ) High Text Markup Language
- ঘ) HyperText Markup Language

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** HTML = **HyperText Markup Language**।
ক, খ ও গ) এই নামগুলো ভুল বা বানানো; কোনোটিই HTML-এর পূর্ণরূপ নয়।

---

### প্রশ্ন ২ 🟡 (Medium)

Flexbox-এ `flex-direction: row` (Default) থাকলে **Main Axis** বরাবর Item সাজানো নিয়ন্ত্রণ করে কোন Property?

- ক) align-items
- খ) justify-content
- গ) flex-wrap
- ঘ) order

✅ **উত্তর: খ**
**ব্যাখ্যা:** `justify-content` **Main Axis** বরাবর সারিবদ্ধ করে।
ক) `align-items` Cross Axis বরাবর কাজ করে। গ) `flex-wrap` Item নতুন লাইনে যাবে কি না ঠিক করে। ঘ) `order` Item-এর ক্রম বদলায়।

---

### প্রশ্ন ৩ 🟢 (Easy)

CSS Box Model-এ ভেতর থেকে বাইরের সঠিক ক্রম কোনটি?

- ক) Content → Padding → Border → Margin
- খ) Content → Border → Padding → Margin
- গ) Content → Margin → Padding → Border
- ঘ) Padding → Content → Border → Margin

✅ **উত্তর: ক**
**ব্যাখ্যা:** ক্রম: **Content → Padding → Border → Margin**।
খ) Padding Border-এর **ভেতরে**, বাইরে নয়। গ) Margin সবচেয়ে বাইরে। ঘ) Content সবার ভেতরে।

---

### প্রশ্ন ৪ 🟡 (Medium)

নিচের কোন CSS Selector-এর Specificity সবচেয়ে **বেশি** (Inline Style ও `!important` বাদে)?

- ক) `p`
- খ) `.box`
- গ) `#box`
- ঘ) `div p`

✅ **উত্তর: গ**
**ব্যাখ্যা:** ID Selector = **100**।
ক) `p` = 1। খ) `.box` = 10। ঘ) `div p` = 1 + 1 = 2।

---

### প্রশ্ন ৫ 🔴 (Tricky)

HTML Form Submit করলে কোন Attribute-যুক্ত Field-এর মান Server-এ পাঠানো **হয় না**?

- ক) readonly
- খ) required
- গ) type="hidden"
- ঘ) disabled

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** `disabled` Field Submit হয় না।
ক) `readonly` Field-এর মান পাঠানো **হয়**। খ) `required` শুধু Validation-এর নিয়ম, মান সাধারণভাবেই যায়। গ) `hidden` Field-ও পাঠানো হয়।

---

### প্রশ্ন ৬ 🟢 (Easy)

নিচের কোনটি HTML5-এর Semantic Element?

- ক) `<article>`
- খ) `<div>`
- গ) `<span>`
- ঘ) `<font>`

✅ **উত্তর: ক**
**ব্যাখ্যা:** `<article>` স্বয়ংসম্পূর্ণ কনটেন্ট নির্দেশ করে (অর্থ বহন করে)।
খ) ও গ) `<div>`, `<span>` কোনো অর্থ বহন করে না (Non-semantic)। ঘ) `<font>` HTML5-এ বাতিল (Deprecated) Presentational Tag।

---

### প্রশ্ন ৭ 🟡 (Medium)

JavaScript ভাষাটি কে তৈরি করেন?

- ক) Tim Berners-Lee
- খ) Brendan Eich
- গ) Rasmus Lerdorf
- ঘ) Ryan Dahl

✅ **উত্তর: খ**
**ব্যাখ্যা:** **Brendan Eich** (Netscape, 1995)।
ক) Tim Berners-Lee WWW-এর উদ্ভাবক। গ) Rasmus Lerdorf PHP-এর স্রষ্টা। ঘ) Ryan Dahl Node.js-এর স্রষ্টা।

---

### প্রশ্ন ৮ 🔴 (Tricky)

JavaScript-এ `typeof null` কী ফেরত দেয়?

- ক) "null"
- খ) "undefined"
- গ) "object"
- ঘ) "string"

✅ **উত্তর: গ**
**ব্যাখ্যা:** `typeof null` → **"object"** (ভাষার পুরোনো, স্বীকৃত Bug)।
ক) "null" ফেরত আসে না। খ) "undefined" আসে `typeof undefined`-এর ক্ষেত্রে। ঘ) null String নয়।

---

### প্রশ্ন ৯ 🟢 (Easy)

AJAX-এর মূল সুবিধা কোনটি?

- ক) Server ছাড়াই ওয়েবসাইট চালানো
- খ) Database Encrypt করা
- গ) HTML-কে CSS-এ রূপান্তর করা
- ঘ) সম্পূর্ণ Page Reload ছাড়াই Server-এর সাথে ডেটা আদান-প্রদান

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** AJAX Background-এ ডেটা নিয়ে Page-এর অংশ আপডেট করে।
ক) AJAX Server-এর সাথেই যোগাযোগ করে, Server বাদ দেয় না। খ) Encryption AJAX-এর কাজ নয়। গ) এমন কোনো রূপান্তর AJAX করে না।

---

### প্রশ্ন ১০ 🟡 (Medium)

নিচের কোনটি **Valid JSON**?

- ক) `{"name": "Rahim", "age": 25}`
- খ) `{name: "Rahim", age: 25}`
- গ) `{'name': 'Rahim'}`
- ঘ) `{"name": "Rahim", "age": 25,}`

✅ **উত্তর: ক**
**ব্যাখ্যা:** JSON-এ Key ও String **Double Quote**-এ থাকতে হয় এবং Trailing Comma চলে না।
খ) Key-তে Quote নেই (JS Object-এ চলে, JSON-এ না)। গ) Single Quote অবৈধ। ঘ) শেষে অতিরিক্ত কমা (Trailing Comma) অবৈধ।

---

### প্রশ্ন ১১ 🔴 (Tricky)

**Event Bubbling** সম্পর্কে কোনটি সঠিক?

- ক) Event বাইরের Element থেকে ভেতরের Element-এর দিকে যায়
- খ) Event ভেতরের (Target) Element থেকে বাইরের Parent Element-এর দিকে ওঠে
- গ) Event শুধু Target Element-এই সীমাবদ্ধ থাকে
- ঘ) Event সরাসরি Server-এ উঠে যায়

✅ **উত্তর: খ**
**ব্যাখ্যা:** Bubbling = **Target থেকে বাইরের দিকে** (Parent-এর দিকে)।
ক) এটি Capturing-এর বর্ণনা। গ) Bubbling-এ Event ওপরের Ancestor-দেরও ছোঁয়। ঘ) Event Browser-এর DOM-এ ঘটে, Server-এ ওঠে না।

---

### প্রশ্ন ১২ 🟡 (Medium)

PHP-এর বর্তমান পূর্ণরূপ কী?

- ক) Personal Home Page
- খ) Private Hypertext Processor
- গ) PHP: Hypertext Preprocessor
- ঘ) Programmed Hypertext Page

✅ **উত্তর: গ**
**ব্যাখ্যা:** PHP একটি **Recursive Acronym**: "PHP: Hypertext Preprocessor"।
ক) "Personal Home Page" ছিল **আদি নাম**। খ) ও ঘ) ভুল/বানানো নাম।

---

### প্রশ্ন ১৩ 🟢 (Easy)

Node.js কী?

- ক) Chrome V8 Engine-এর ওপর নির্মিত JavaScript Runtime Environment
- খ) একটি CSS Framework
- গ) একটি Relational Database
- ঘ) একটি Web Browser

✅ **উত্তর: ক**
**ব্যাখ্যা:** Node.js Browser-এর বাইরে JavaScript চালানোর **Runtime Environment**।
খ) CSS Framework-এর উদাহরণ Bootstrap। গ) এটি Database নয়। ঘ) এটি Browser নয়।

---

### প্রশ্ন ১৪ 🟢 (Easy)

কোন Web Server শুধু Windows-এ চলে এবং Microsoft-এর তৈরি?

- ক) Apache
- খ) Nginx
- গ) Tomcat
- ঘ) IIS

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** **IIS (Internet Information Services)** Microsoft-এর, শুধু Windows-ভিত্তিক।
ক) Apache Cross-platform। খ) Nginx Cross-platform। গ) Tomcat Java Servlet Container, Cross-platform।

---

### প্রশ্ন ১৫ 🟡 (Medium)

Nginx-এর সবচেয়ে পরিচিত বৈশিষ্ট্য কোনটি?

- ক) শুধু Windows-এ চলে
- খ) Java Servlet চালানোর জন্য তৈরি
- গ) Event-driven, Asynchronous স্থাপত্য; Reverse Proxy ও Load Balancer হিসেবেও জনপ্রিয়
- ঘ) Static File পরিবেশন করতে পারে না

✅ **উত্তর: গ**
**ব্যাখ্যা:** Nginx উচ্চ Concurrency সামলাতে **Event-driven** মডেল ব্যবহার করে।
ক) Nginx Cross-platform। খ) Servlet চালায় Tomcat-এর মতো Container। ঘ) Static File পরিবেশনে Nginx অত্যন্ত দক্ষ।

---

### প্রশ্ন ১৬ 🔴 (Tricky)

REST সম্পর্কে কোনটি সঠিক?

- ক) REST একটি XML-ভিত্তিক Protocol
- খ) REST একটি Architectural Style, যার একটি Constraint হলো Stateless
- গ) REST শুধু XML ফরম্যাট সমর্থন করে
- ঘ) REST-এ Server Client-এর আগের Request মনে রাখে

✅ **উত্তর: খ**
**ব্যাখ্যা:** REST একটি **Architectural Style**; Stateless তার মূল Constraint।
ক) XML-ভিত্তিক Protocol হলো SOAP; REST Protocol-ই নয়। গ) REST JSON, XML, HTML সবই সমর্থন করে। ঘ) REST **Stateless**, Server আগের Request মনে রাখে না।

---

### প্রশ্ন ১৭ 🟡 (Medium)

কোন প্রযুক্তিতে Client নিজে ঠিক করে দেয় সে কোন Field চায় (Over-fetching এড়াতে) এবং সাধারণত একটি Single Endpoint থাকে?

- ক) SOAP
- খ) FTP
- গ) WSDL
- ঘ) GraphQL

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** **GraphQL**-এ Client Query-তে প্রয়োজনীয় Field উল্লেখ করে।
ক) SOAP-এ কাঠামো নির্ধারিত XML Envelope। খ) FTP ফাইল স্থানান্তর Protocol। গ) WSDL SOAP সার্ভিসের বর্ণনা-ভাষা।

---

### প্রশ্ন ১৮ 🟡 (Medium)

SOAP Message কোন ফরম্যাটে গঠিত হয়?

- ক) XML
- খ) JSON
- গ) CSV
- ঘ) YAML

✅ **উত্তর: ক**
**ব্যাখ্যা:** SOAP **শুধু XML** ব্যবহার করে (Envelope, Header, Body, Fault)।
খ) JSON REST/GraphQL-এ বেশি ব্যবহৃত। গ) ও ঘ) SOAP-এর ফরম্যাট নয়।

---

### প্রশ্ন ১৯ 🔴 (Tricky)

নিচের কোনটি **Microservices**-এর বৈশিষ্ট্য?

- ক) পুরো Application একটি একক Deployable Unit
- খ) প্রতিটি Service স্বাধীনভাবে Deploy ও Scale করা যায়, সাধারণত নিজস্ব Database সহ
- গ) সব Service একটি Shared Database ব্যবহার করতে বাধ্য
- ঘ) Network Latency-র কোনো প্রভাব নেই

✅ **উত্তর: খ**
**ব্যাখ্যা:** Microservices-এর মূল সুবিধা স্বাধীন Deploy/Scale ও Service-ভিত্তিক Database।
ক) এটি Monolithic-এর বৈশিষ্ট্য। গ) Shared DB বাধ্যতামূলক নয়; বরং সাধারণত আলাদা DB। ঘ) Distributed হওয়ায় Network Latency একটি বাস্তব চ্যালেঞ্জ।

---

### প্রশ্ন ২০ 🔴 (Tricky)

Middleware সম্পর্কে কোনটি সঠিক?

- ক) শুধু Database সংক্রান্ত সফটওয়্যারকে Middleware বলে
- খ) Middleware কেবল একটি Hardware Device
- গ) এটি এমন Software Layer, যা বিভিন্ন Application/System-এর মধ্যে যোগাযোগ ও ডেটা ব্যবস্থাপনা সহজ করে (যেমন Message Queue, ODBC/JDBC)
- ঘ) Middleware হলো Web Browser-এর একটি অংশ

✅ **উত্তর: গ**
**ব্যাখ্যা:** Middleware হলো সিস্টেমগুলোর মধ্যবর্তী "Software Glue"।
ক) Database Middleware (ODBC/JDBC) একটি ধরন মাত্র; আরও বহু ধরন আছে (MOM, RPC, ESB)। খ) এটি Software। ঘ) Middleware Browser-এর অংশ নয়।

---

# Section 9: Quick Revision & Memory Tricks

## 9.1 এক লাইনের পার্থক্য

| তুলনা                                 | এক লাইনে                                                       |
| ------------------------------------- | -------------------------------------------------------------- |
| HTML vs CSS vs JS                     | **কাঠামো** vs **সাজসজ্জা** vs **আচরণ**                         |
| `<a>` vs `<link>`                     | Hyperlink vs Stylesheet সংযোগ                                  |
| `readonly` vs `disabled`              | readonly **Submit হয়**; disabled **হয় না**                   |
| Class vs ID                           | `.` একাধিক Element; `#` **Unique**, Specificity বেশি           |
| `em` vs `rem`                         | **Parent** সাপেক্ষে vs **Root** সাপেক্ষে                       |
| `display:none` vs `visibility:hidden` | জায়গা **নেয় না** vs জায়গা **নেয়**                          |
| content-box vs border-box             | `width` = শুধু Content vs Content+Padding+Border               |
| Flexbox vs Grid                       | **এক-মাত্রিক** vs **দ্বি-মাত্রিক**                             |
| Canvas vs SVG                         | **Raster (Pixel)** vs **Vector**                               |
| `==` vs `===`                         | মান vs **মান+Type**                                            |
| `var` vs `let/const`                  | **Function** Scope vs **Block** Scope                          |
| `JSON.parse` vs `stringify`           | String→Object vs Object→String                                 |
| Bubbling vs Capturing                 | **ভেতর→বাইরে** vs **বাইরে→ভেতর**                               |
| DOM vs BOM                            | Document vs Browser                                            |
| Client-side vs Server-side            | Browser-এ, Code দৃশ্যমান vs Server-এ, Code লুকানো, DB Access   |
| Web Server vs App Server              | **Static** vs **Dynamic/Business Logic**                       |
| Apache vs Nginx                       | Process/Thread, `.htaccess` vs **Event-driven**, Reverse Proxy |
| REST vs SOAP vs GraphQL               | **Style** vs **Protocol (XML)** vs **Query Language**          |
| XML vs JSON                           | Tag, ভারী, Comment আছে vs Key-Value, হালকা, Comment নেই        |
| Monolith vs Microservices             | একক Unit vs স্বাধীন ছোট Service                                |

## 9.2 Memory Tricks

- **Box Model:** "**CPBM**": **C**ontent → **P**adding → **B**order → **M**argin (ভেতর→বাইরে)
- **Specificity:** "**১০০০ – ১০০ – ১০ – ১**": Inline → ID → Class → Element
- **Flexbox:** "**J**ustify = **M**ain, **A**lign = **C**ross" (J-M, A-C)
- **Margin শর্টহ্যান্ড:** **TRouBLe** = **T**op, **R**ight, **B**ottom, **L**eft (ঘড়ির কাঁটা)
- **CRUD ↔ HTTP:** Create = **POST**, Read = **GET**, Update = **PUT/PATCH**, Delete = **DELETE**
- **REST-এর ছয় শর্ত:** ক্লায়েন্ট-সার্ভার, স্টেটলেস, ক্যাশযোগ্য, ইউনিফর্ম ইন্টারফেস, লেয়ার্ড, (ঐচ্ছিক) Code on Demand
- **SOAP কাঠামো:** "**E**nvelope ⊃ (**H**eader ঐচ্ছিক) + **B**ody (বাধ্যতামূলক)"
- **LAMP:** **L**inux, **A**pache, **M**ySQL, **P**HP; **LEMP**-এ "E" = Nginx (**E**ngine-x)
- **MEAN:** Mongo, Express, Angular, Node; **MERN**-এ Angular-এর জায়গায় **R**eact
- **Server-side ভাষা মনে রাখতে:** "**P**HP, **N**ode, **A**SP.NET, **J**SP" = পান-জ (PNAJ)
- **JSON-এর নিষিদ্ধ তালিকা:** Single Quote, Comment, Trailing Comma, `undefined`, Function

## 9.3 Last-Minute Checklist ✅

- [ ] HTML = Markup Language; `<!DOCTYPE>` ট্যাগ নয়; HTML5 = 2014
- [ ] `readonly` (Submit হয়) বনাম `disabled` (হয় না); `name` ছাড়া ডেটা যায় না
- [ ] Semantic Element: header, nav, main, section, article, aside, footer
- [ ] CSS: তিন পদ্ধতি; Selector; Specificity (1000/100/10/1); Box Model ও আকার হিসাব
- [ ] Flexbox: justify-content (Main), align-items (Cross); Flex বনাম Grid
- [ ] Responsive: Viewport Meta, Media Query, Mobile-first, Bootstrap 12-column
- [ ] JS: Brendan Eich 1995; `typeof null`; `==` বনাম `===`; var/let/const
- [ ] DOM বনাম BOM; Event Bubbling বনাম Capturing; `preventDefault`
- [ ] AJAX (Page Reload ছাড়া), JSON নিয়ম, `parse`/`stringify`
- [ ] Client-side Validation যথেষ্ট নয়; Node.js = Server-side JavaScript
- [ ] PHP (Lerdorf), Node.js (Ryan Dahl, V8), ASP.NET (Microsoft), JSP (Servlet, Tomcat)
- [ ] Apache (.htaccess), Nginx (Event-driven), IIS (শুধু Windows); LAMP/MEAN
- [ ] REST (Style, Stateless, Fielding 2000) বনাম SOAP (XML, WSDL) বনাম GraphQL (Single Endpoint, Facebook)
- [ ] XML বনাম JSON; Monolith বনাম Microservices; Middleware-এর ধরন

---

**➡️ পরবর্তী:** Part 3 (Hosting/CDN/Load Balancer/Caching/Proxy/SEO, Email/FTP/Browser, Web Security/MVC/CMS/E-commerce/E-governance)
