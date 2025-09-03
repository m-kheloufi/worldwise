🌍 WorldWise

WorldWise is a React + TypeScript application that allows users to manage and explore cities and countries they’ve visited.
It demonstrates global state management, authentication, and protected routing in a modern React app.

🚀 Features

Authentication System

Fake login/logout with a hardcoded user.

Stores authenticated user in a global context (AuthContext).

Protects routes so only logged-in users can access the app layout.

Cities Management

Fetches cities from a mock backend (json-server on http://localhost:8000/cities).

Add new cities with a form.

View details for a specific city.

Delete cities.

Uses CitiesContext + useReducer to manage CRUD actions.

Navigation

Public routes: /, /product, /pricing, /login.

Protected routes under /app:

/app/cities

/app/cities/:id

/app/countries

/app/form

Fallback route (\*) for not found pages.

🛠️ Tech Stack

React 18 + TypeScript

React Router v6

Context API + useReducer (global state management)

CSS Modules (styling)

json-server (mock API backend)

📂 Project Structure
src/
│
├── App.tsx # Main router and providers
├── contexts/ # Global state (Contexts)
│ ├── CitiesContext.tsx # Manage cities CRUD
│ └── FakeAuthContext.tsx# Authentication state
│
├── pages/ # Page components
│ ├── Homepage.tsx
│ ├── Product.tsx
│ ├── Pricing.tsx
│ ├── Login.tsx
│ ├── AppLayout.tsx
│ ├── ProtectedRoute.tsx
│ └── PageNotFound.tsx
│
├── components/ # Reusable UI & features
│ ├── CityList.tsx
│ ├── CountryList.tsx
│ ├── CityC.tsx
│ ├── Form.tsx
│ └── User.tsx
│
├── Models/ # TypeScript models
│ └── City.ts
│
└── styles/ (or CSS Modules)

📖 Key Concepts Learned
🔹 Context API + useReducer

CitiesContext:

Manages cities, currentCity, and isLoading.

Provides CRUD functions (getCity, createCity, deleteCity).

Uses useReducer to keep logic organized.

AuthContext:

Manages user and isAuthenticated.

Provides login and logout functions.

Uses a fake hardcoded user for simplicity.

🔹 Protected Routing

ProtectedRoute checks if the user is authenticated.

If not → redirects to /login.

If yes → renders the requested component.

This ensures only logged-in users can access the /app/\* routes.

🔹 React Router

Learned:

Nested routes with <Route>.

Redirection with <Navigate replace />.

Dynamic routes (/cities/:id).

Handling 404 with a wildcard (\*).

⚡ How to Run

Install dependencies:

npm install

Start mock backend (json-server):

npx json-server --watch data/db.json --port 8000

Start the app:

npm run dev

✅ Summary

WorldWise helped me practice:

Combining Context API and useReducer for scalable state management.

Implementing a simple authentication system.

Using React Router v6 with protected routes and nested layouts.

## 📦 Mock Backend (json-server)

We use [`json-server`](https://github.com/typicode/json-server) to simulate a REST API.

Your `db.json` looks like this:

```json
{
  "cities": [
    {
      "cityName": "Lisbon",
      "country": "Portugal",
      "emoji": "🇵🇹",
      "date": "2027-10-31T15:59:59.138Z",
      "notes": "My favorite city so far!",
      "position": { "lat": 38.727881642324164, "lng": -9.140900099907554 },
      "id": 73930385
    },
    {
      "cityName": "Madrid",
      "country": "Spain",
      "emoji": "🇪🇸",
      "date": "2027-07-15T08:22:53.976Z",
      "notes": "",
      "position": { "lat": 40.46635901755316, "lng": -3.7133789062500004 },
      "id": 17806751
    },
    {
      "cityName": "Berlin",
      "country": "Germany",
      "emoji": "🇩🇪",
      "date": "2027-02-12T09:24:11.863Z",
      "notes": "Amazing 😃",
      "position": { "lat": 52.53586782505711, "lng": 13.376933665713324 },
      "id": 98443197
    }
  ]
}
```

### ▶️ Start the API

Run:

```bash
npx json-server --watch data/db.json --port 8000
```

API Endpoints:

- `GET    http://localhost:8000/cities` → all cities
- `GET    http://localhost:8000/cities/:id` → single city
- `POST   http://localhost:8000/cities` → add a city
- `DELETE http://localhost:8000/cities/:id` → delete a city

---

## 🧑‍💻 Learned Concepts

- How to use **Context API** with **useReducer** for scalable state management
- How to protect routes with **React Router** + custom `ProtectedRoute`
- How to integrate a frontend app with a **mock backend API**
- How to structure reusable logic with **custom hooks**

---

## 📜 License

Free to use for learning purposes.
