// FULL LIBRARY MANAGEMENT WEB (FRONTEND + BACKEND + LOGIN + BORROW)

// ================= BACKEND =================
// File: backend/server.js

require("dotenv").config();
const express = require("express");
const mongoose = require("mongoose");
const cors = require("cors");

const app = express();
app.use(cors());
app.use(express.json());

mongoose.connect(process.env.MONGO_URL)
  .then(()=>console.log("MongoDB connected"));

const User = require("./models/User");
const Book = require("./models/Book");
const Borrow = require("./models/Borrow");

// ===== AUTH =====
app.post("/api/register", async (req, res) => {
  const user = new User(req.body);
  await user.save();
  res.json(user);
});

app.post("/api/login", async (req, res) => {
  const user = await User.findOne(req.body);
  if (!user) return res.status(401).json({ msg: "Invalid" });
  res.json(user);
});

// ===== BOOK =====
app.get("/api/books", async (req, res) => {
  const books = await Book.find();
  res.json(books);
});

app.post("/api/books", async (req, res) => {
  const book = new Book(req.body);
  await book.save();
  res.json(book);
});

app.delete("/api/books/:id", async (req, res) => {
  await Book.findByIdAndDelete(req.params.id);
  res.json({ msg: "Deleted" });
});

// ===== BORROW =====
app.post("/api/borrow", async (req, res) => {
  const borrow = new Borrow(req.body);
  await borrow.save();
  res.json(borrow);
});

app.get("/api/borrow", async (req, res) => {
  const data = await Borrow.find().populate("book user");
  res.json(data);
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log("Server running"));


// ===== MODELS =====
// User.js
const mongoose = require("mongoose");
const UserSchema = new mongoose.Schema({
  username: String,
  password: String
});
module.exports = mongoose.model("User", UserSchema);

// Book.js
const BookSchema = new mongoose.Schema({
  title: String,
  author: String,
  quantity: Number,
});
module.exports = mongoose.model("Book", BookSchema);

// Borrow.js
const BorrowSchema = new mongoose.Schema({
  user: { type: mongoose.Schema.Types.ObjectId, ref: "User" },
  book: { type: mongoose.Schema.Types.ObjectId, ref: "Book" },
  date: { type: Date, default: Date.now }
});
module.exports = mongoose.model("Borrow", BorrowSchema);


// ================= FRONTEND =================
// index.html
<!DOCTYPE html>
<html>
<head>
  <title>Library</title>
</head>
<body>
<h1>Login</h1>
<input id="user" placeholder="username">
<input id="pass" placeholder="password">
<button onclick="login()">Login</button>
<script src="app.js"></script>
</body>
</html>

// dashboard.html
<!DOCTYPE html>
<html>
<body>
<h1>Library Dashboard</h1>
<input id="title" placeholder="title">
<input id="author" placeholder="author">
<input id="quantity" placeholder="quantity">
<button onclick="addBook()">Add</button>
<div id="books"></div>
<script src="app.js"></script>
</body>
</html>

// app.js
const API = "http://localhost:3000/api";
let currentUser;

function login() {
  fetch(API+"/login", {
    method:"POST",
    headers:{"Content-Type":"application/json"},
    body: JSON.stringify({
      username: user.value,
      password: pass.value
    })
  })
  .then(res=>res.json())
  .then(data=>{
    currentUser = data;
    window.location = "dashboard.html";
  });
}

function addBook(){
  fetch(API+"/books",{
    method:"POST",
    headers:{"Content-Type":"application/json"},
    body: JSON.stringify({title:title.value,author:author.value,quantity:quantity.value})
  }).then(loadBooks);
}

function loadBooks(){
  fetch(API+"/books")
  .then(res=>res.json())
  .then(data=>{
    books.innerHTML="";
    data.forEach(b=>{
      books.innerHTML += `<div>${b.title} <button onclick="borrow('${b._id}')">Borrow</button></div>`;
    });
  });
}

function borrow(id){
  fetch(API+"/borrow",{
    method:"POST",
    headers:{"Content-Type":"application/json"},
    body: JSON.stringify({user:currentUser._id,book:id})
  });
}

loadBooks();
