# Task Manager API

## Description

A simple REST API built using Node.js, Express, and MongoDB to manage tasks.

## Features

- Create, Read, Update, Delete tasks

## Tech Stack

- Node.js
- Express
- MongoDB

## Setup Instructions

1. Clone repo
2. Run:
   npm install
3. Create `.env` file:
   MONGO_URI=your_connection_string
4. Run:
   node app.js

## API Endpoints

GET /tasks  
POST /tasks  
PUT /tasks/:id  
DELETE /tasks/:id

## Sample Request (POST)

{
"title": "Complete assignment"
}
