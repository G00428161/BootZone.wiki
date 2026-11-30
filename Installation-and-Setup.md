## Requirements

Before running BootZone, the following are required:

- Node.js and npm
- Git
- Visual Studio Code
- MongoDB Atlas account
- Web browser

## Installation

1. Clone the BootZone GitHub repository.
2. Open the project in Visual Studio Code.
3. Install the required dependencies using `npm install` in both the client and server folders.
4. Create a `.env` file inside the server folder.
5. Configure the `MONGO_URI` variable using a valid MongoDB Atlas connection string.

The `.env` file is excluded from GitHub to protect database credentials.

## Running the Backend

Open Command Prompt and enter:

```
cd BootZone
cd server
node server.js
```

The backend runs on port 4000 and connects to MongoDB Atlas.

## Running the Frontend

Open a second Command Prompt and enter:

```
cd BootZone
cd client
npm run dev
```

## Accessing the Application

Open a web browser and visit:

http://localhost:5173/

Both the frontend and backend must remain running while using BootZone.

## Updating the Project

Use `git pull` inside the BootZone folder to retrieve the latest version from GitHub.