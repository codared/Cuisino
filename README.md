# Cuisino

Cuisino is a food-ordering app for students at Afe Babalola University (ABUAD). It was James Ohue's defended final-year project. Students browse cafeteria meals, place an order, and pay. Cafeteria admins manage meals and order status. The home screen asks a separate service for meal recommendations.

## Features

- Register and log in as a student, or as a cafeteria admin. Admin accounts require that cafeteria's admin key.
- Browse five cafeterias: Cafeteria 1, Smoothie Shack, Cafeteria 2, Med Cafeteria, and Seasons Deli.
- Open a meal, add sides, packing, and delivery, then place an order.
- Pay for an order with Paystack. The menu service verifies the payment reference.
- Students see their own orders. Admins see orders for one cafeteria and can update the status.
- Admins can add, edit, and delete meals.
- Home shows trending meals (highest average rating) and a "Top Picks for You" row from the recommendation service.

The rating screen is not registered in the navigator. The admin "post notification" button is disabled in the UI ("Feature coming soon"). The menu service in this repo does not start a Socket.IO server.

## Architecture

Three processes. The app talks to the menu API and the recommendation API separately. Those two services do not call each other.

```text
Expo app (FE)
  |-- REST --> menu service (BE/menu_service, Express + MongoDB)
  |-- GET /recommend/{userId} --> knn service (BE/knn_service, FastAPI)
```

| Piece | Role |
| --- | --- |
| `FE` | Expo React Native app. Auth state is kept in memory and in AsyncStorage under the key `user`. |
| `BE/menu_service` | Express API (`server.js`) for accounts, meals, orders, payments, ratings, and notifications. Data is in MongoDB via Mongoose. |
| `BE/knn_service` | FastAPI app (`knn_api.py`). On startup it loads `orders_simple.csv` and `meals.json` from its own directory, builds a binary user-item matrix, and fits a user-based KNN model. |

The deployed app calls `https://cuisino.onrender.com` for the menu API and `https://cuisino-knn-service.onrender.com` for recommendations. Those hosts are written in the frontend source. This repo does not switch them with an environment variable.

## How recommendations work

The home screen sends the logged-in account id to `GET /recommend/{userId}`.

The model is user-based collaborative filtering:

1. `orders_simple.csv` is one row per distinct `(user_id, meal_id)` pair.
2. That becomes a binary user-item matrix (ordered = 1, not ordered = 0).
3. `NearestNeighbors` is fit with cosine distance and 3 neighbours.
4. For a user who is in the matrix, the service takes the other two neighbours, collects meal ids they ordered, and removes meals the user already ordered.
5. Those meal ids are turned into the `{id, name}` objects in `BE/knn_service/meals.json`.

Account ids and training ids are different. Training rows use ids such as `user_1` and `user_2`. A logged-in account id is the MongoDB `_id` string. Login and registration return that string as `user.userId`, and the app stores it and sends it on the recommendation request. The service accepts the id only when that exact string is a row in the matrix (surrounding whitespace is ignored). It does not map an ObjectId onto `user_1`, because those rows are not that person's orders.

Two existing fallbacks, left as they were:

- **Unknown user.** If the id is not in the matrix, the service returns HTTP 200 and `{ "recommended_meals": [] }`. It does not raise. The home screen treats an empty list the same way it treats a user with no id: it fills Top Picks with 5 meals drawn at random from `GET /meals` (the live menu). The same random fill is used for the trending row when `GET /meals/trending` comes back empty.
- **Known user, nothing new from neighbours.** If the user is in the matrix but every neighbour meal is one they already ordered, the service returns the 3 most-ordered meal ids in `orders_simple.csv` (a popularity list), as objects from `meals.json`. Those objects only have `id` and `name`.

Favourites are not an input. The app has no favourites or saved-meals feature. Meal ratings stored by the menu service are not read by `knn_api.py`. The matrix is built only from order pairs.

`POST /retrain` reloads the same CSV and JSON and fits the model again.

## Tech stack

- **App:** Expo SDK 53, React Native 0.79, React Navigation, AsyncStorage
- **Menu API:** Node.js, Express 5, Mongoose 8, MongoDB, JWT, bcrypt, Paystack verify call
- **Recommendations:** Python, FastAPI, Uvicorn, pandas, scikit-learn

## Run it

Each service has its own directory and its own dependencies. Start the menu API and the recommendation API before expecting the app to load data. The app, as checked in, still calls the Render hosts above.

### Menu service

```bash
cd BE/menu_service
npm install
node server.js
```

The process listens on port 5000 unless `PORT` is set. It connects to MongoDB with the connection string written in `server.js`.

### Recommendation service

Run this from `BE/knn_service`. The loader opens `orders_simple.csv` and `meals.json` by relative path.

```bash
cd BE/knn_service
pip install -r requirements.txt
python knn_api.py
```

The process listens on port 10000 unless `PORT` is set.

A known training id returns neighbour meals:

```bash
curl http://127.0.0.1:10000/recommend/user_1
```

An account id that is not in the CSV returns an empty list (the app then shows the random menu fallback):

```bash
curl http://127.0.0.1:10000/recommend/507f1f77bcf86cd799439011
```

### App

The frontend lockfile is Yarn.

```bash
cd FE
yarn install
yarn start
```

`yarn android`, `yarn ios`, and `yarn web` are also defined. Pointing the app at local servers means changing the host strings in the screens and in `FE/src/context/UserContext.js`.

## Environment variables

Names only. Do not commit values.

| Process | Variable | Used for |
| --- | --- | --- |
| Menu service | `PORT` | HTTP port. Defaults to 5000 when unset. |
| Menu service | `JWT_SECRET` | Signing login tokens. A default is written in `server.js` when this is unset. |
| Recommendation service | `PORT` | HTTP port. Defaults to 10000 when unset. |

The menu service does not read a database URL from the environment. The MongoDB connection string and the Paystack secret used by payment verification are written in `BE/menu_service/server.js`. The app has no environment variables; API hosts are constants in the source.

## Dataset

The recommendation model is trained from files in `BE/knn_service`, not from live MongoDB orders.

- `orders.csv` is about 100 orders for `user_1` through `user_20`, over 10 meals. Every timestamp is `03:32:06` on dates in late April and May 2025.
- `simplify_orders.py` rewrites that file to `orders_simple.csv`, keeping only distinct `user_id` and `meal_id`. That CSV is what `knn_api.py` loads. There is no other generator script in the repo.
- `BE/users.csv` is the same kind of placeholder: `user1`–`user20` plus five admin rows, with a role and a cafeteria number. No names, emails, or phone numbers.
- `BE/README.md` originally called this a dummy CSV. The files match that: synthetic ids and a repeated clock time, not an export of student accounts.

`BE/menu_service/users.json` is separate. The running API and the KNN service do not load it. It holds three account records (names, email addresses, a phone number, and plaintext passwords). `BE/menu_service/orders.json` mixes a few synthetic ids (`user_3`, `user_5`) with orders for one of those account ids. Treat `users.json` as sensitive; it is not the training set, and it does not belong in a public copy of the repo.

## Screenshots

Add the images listed in [docs/screenshots/README.md](docs/screenshots/README.md). None are checked in yet.

- `docs/screenshots/login.png` — placeholder for the login screen
- `docs/screenshots/home.png` — placeholder for home and Top Picks
- `docs/screenshots/meal-details.png` — placeholder for meal details
- `docs/screenshots/orders.png` — placeholder for student orders
- `docs/screenshots/admin-orders.png` — placeholder for admin orders
