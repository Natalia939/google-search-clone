# 🌐 Google Search Clone

A front-end clone of **Google Search**, **Google Image Search**, and **Google Advanced Search**, built as part of **Harvard’s CS50 Web Programming with Python and JavaScript** course.  
This project replicates Google’s clean design and search form functionality using only **HTML** and **CSS**, with real queries submitted to Google’s servers.

---

## 📖 Overview

This project recreates the layout and basic behavior of Google’s main search interfaces:
- The main search page with “Google Search” and “I’m Feeling Lucky” buttons  
- The image search page with queries submitted using Google’s image search parameter  
- The advanced search page with refined filtering options for search queries  

The goal of the project is to demonstrate understanding of:
- HTML forms and GET requests  
- URL query parameters  
- Semantic structure and styling with CSS  

---

## 🚀 Features

### 🔎 Main Search Page (`index.html`)
- Search input that submits directly to [Google Search](https://www.google.com/search)  
- “I’m Feeling Lucky” button that redirects to the first result  
- Navigation links to Image Search and Advanced Search pages  
- Centered layout with rounded search bar and clean styling  

### 🖼️ Image Search Page (`images.html`)
- Dedicated page for Google Image Search  
- Automatically sets `tbm=isch` query parameter  
- Linked navigation back to the main search page  

### ⚙️ Advanced Search Page (`advanced.html`)
- Four separate fields for refined queries:
  - **All these words**
  - **This exact word or phrase**
  - **Any of these words**
  - **None of these words**
- Blue “Advanced Search” button styled similarly to Google’s  
- Fully functional — sends GET request to Google with all specified parameters  

---

## 🧩 File Structure
google-search-clone/
├── index.html # Main Google Search page
├── images.html # Google Image Search page
├── advanced.html # Google Advanced Search page
├── styles.css # Shared styling for all pages
├── google-logo.png # Logo for main page
└── image-logo.png # Logo for image search page


---

## 🛠️ Technologies Used

- **HTML5** – semantic structure, forms, and layout  
- **CSS3** – styling and layout alignment  

---

## 💻 How to Run Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/Natalia939/google-search-clone.git


