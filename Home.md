To create the web application based on the provided statement, I'll use ReactJS for the frontend, Node.js with Express for the backend, MongoDB for the database, and Tailwind CSS for styling. Here's a simplified version of the code:

Backend (Node.js with Express):
1)Set up the server and routes for authentication, registration, profile creation, internship listing, and applying.
2)Implement authentication middleware to protect routes that require authentication.
3)Set up MongoDB to store user data, profile information, and internship details.

// server.js

const express = require('express');
const app = express();
const PORT = process.env.PORT || 5000;

// Middleware
app.use(express.json());

// Routes
app.use('/auth', require('./routes/auth'));
app.use('/profile', require('./routes/profile'));
app.use('/internships', require('./routes/internships'));

app.listen(PORT, () => console.log(`Server running on port ${PORT}`));

Frontend (ReactJS):-
1)Create components for authentication (login, registration), profile creation, internship listing, and applying.
2)Implement functionality to fetch internships from the backend and display them.
3)Design UI elements to collect profile information and display real-time coins earned.
4)Implement authentication and registration forms with email OTP.
5)Develop forms for creating profiles and applying for internships.

// AuthenticationForm.js

import React, { useState } from 'react';

const AuthenticationForm = ({ onSubmit, buttonText }) => {
  const [email, setEmail] = useState('');
  const [otp, setOTP] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();
    onSubmit({ email, otp });
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="email" value={email} onChange={(e) => setEmail(e.target.value)} />
      <input type="text" value={otp} onChange={(e) => setOTP(e.target.value)} />
      <button type="submit">{buttonText}</button>
    </form>
  );
};

export default AuthenticationForm;
Database (MongoDB):-
Set up MongoDB to store user data, profile information, and internship details.
Define schemas for users, profiles, and internships.
// models/User.js

const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  email: { type: String, required: true },
  otp: { type: String, required: true },
  // Other user fields
});

module.exports = mongoose.model('User', userSchema);

Deployment:-

Deploy the backend on a platform like Heroku or AWS.
Deploy the frontend on platforms like Vercel or Netlify.
This is a high-level overview of how you can implement the web application based on the provided statement. You'll need to fill in the details and implement specific functionalities according to your requirements.
