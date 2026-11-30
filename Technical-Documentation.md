## Application Structure

BootZone is built using the MERN stack. I separated the project into two main folders, client and server, to keep the code organised and easier to manage.

## Frontend

I used React and Vite to build the frontend of the website. React Router was used to allow users to navigate between the Home, Football Boots and Add Boot pages.

The application contains four main components:

- Navbar.jsx – Displays the navigation bar.
- Home.jsx – Displays the homepage.
- BootList.jsx – Displays the football boots, search bar and filters.
- BootForm.jsx – Allows users to add and edit football boots.

CSS was used to give the website a simple and consistent design.

## Backend

The backend was developed using Node.js and Express.js. The server runs on port 4000, and Axios is used to communicate between the frontend and backend.

The application uses four main HTTP methods:

- GET – Retrieves football boots.
- POST – Adds a new football boot.
- PUT – Updates an existing football boot.
- DELETE – Removes a football boot.

## Database

I used MongoDB Atlas to store the football boot information online. Mongoose was used to connect the application to the database and define the structure of the data.

Each football boot contains the following information:

- Name
- Brand
- Price
- Surface type
- Colour
- Image
- Description

## Additional Features

To make BootZone more useful, I added a search bar and filters for brand and surface type. Users can combine these options to find specific football boots without having to browse the entire catalogue.

## Version Control

GitHub was used throughout the development of BootZone to save changes, track progress and manage project tasks.