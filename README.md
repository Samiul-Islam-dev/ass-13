# Express Assignment

Basic Express.js app for practicing routing, request handling and responses.

## Run

```
npm install
npm start
```

Server runs on http://localhost:5000

## Routes

| Method | Route | Result |
|--------|-------|--------|
| GET | / | Server Running Successfully |
| GET | /welcome | Welcome to Express Learning |
| GET | /student | JSON with name, course, batch |
| GET | /search?name=Monib&course=MERN | Query data as JSON |
| POST | /register | Returns the JSON body |
| POST | /product?id=101 | Returns the id query |
| POST | /login | Returns username and password headers |
