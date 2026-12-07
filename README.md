# 🍽️ FlavorFind

**Discover local restaurants. Plan food adventures. Create your perfect dining itinerary.**

FlavorFind is a web application designed for travelers, food enthusiasts, and groups who want to discover highly rated local restaurants and organize personalized food itineraries. Users can explore restaurants by city, state, or cuisine, read reviews, and save their favorite dining spots into custom itineraries.

Rather than switching between multiple restaurant discovery and planning platforms, FlavorFind brings restaurant exploration and itinerary management together in one place.

 **Live Application:** [https://flavorfind.onrender.com](https://flavorfind.onrender.com)

---

##  Screenshots

### FlavorFind – Screenshot 1
![FlavorFind Screenshot 1](screenshots/1.png)

### FlavorFind – Screenshot 2
![FlavorFind Screenshot 2](screenshots/2.png)
---

##  Features

- **User Authentication:** Sign up and log in to access personalized functionality.
- **Restaurant Discovery:** Explore restaurants based on city, state, and cuisine.
- **Custom Food Itineraries:** Create, name, and update personalized dining itineraries.
- **Save Restaurants:** Add restaurants to specific itineraries to organize food trips.
- **Restaurant Reviews:** Browse reviews associated with restaurants.
- **Custom SQL Queries:** Retrieve top-rated restaurants by city, calculate average ratings, and track reviews by restaurant or user.
- **Responsive Interface:** Access the application across different browsers and screen sizes.

---

##  Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend application development |
| Flask | Web application framework |
| PostgreSQL | Relational database management |
| SQL | Database queries and CRUD operations |
| Bootstrap | Frontend styling and responsive design |
| HTML/CSS | User interface development |
| Yelp Open Dataset | Restaurant and review data |
| Render | Application hosting and deployment |
| pgAdmin | Database management and administration |

---

##  Database Design

FlavorFind uses a relational PostgreSQL database designed to organize restaurant information, user accounts, reviews, and personalized itineraries.

The database includes the following tables:

- **Users:** Stores user account information.
- **Restaurants:** Stores restaurant details, including location and cuisine information.
- **Itineraries:** Stores personalized food itineraries created by users.
- **Reviews:** Stores restaurant reviews and associated ratings.
- **Photos:** A planned table for storing restaurant photo information.

The database schema was designed with normalization and relational integrity in mind. Relationships between users, restaurants, and itineraries support personalized restaurant planning and efficient data retrieval.

### Data Source

Restaurant and review information was ingested from the [Yelp Open Dataset](https://business.yelp.com/data/resources/open-dataset/).

---

##  Deployment

FlavorFind is deployed on **Render**, with its PostgreSQL database also hosted through Render.

Deployment configuration includes:

- `requirements.txt` for Python dependency management.
- `render.yaml` for deployment configuration.
- Environment variables for database connection credentials.
- A hosted PostgreSQL database connected to the Flask application.

**Visit the live application:** [https://flavorfind.onrender.com](https://flavorfind.onrender.com)

---

##  Known Limitations & Future Improvements

One limitation of the project is the restaurant photo functionality. Although the database schema includes a Photos table, the Yelp Open Dataset no longer provides the `photos.json` file that was originally expected.

As a result, restaurant photos could not be populated through the original dataset.

Potential future improvements include:

- Integrating the **Yelp Fusion API** to retrieve restaurant photo URLs dynamically.
- Implementing user-submitted restaurant reviews directly through the application.
- Adding interactive maps to help users visualize restaurant locations.
- Introducing real-time restaurant filtering.
- Enhancing the authentication experience.
- Improving frontend styling and user experience.

---

## 👩‍💻 Team Contributions

This project was developed collaboratively by **Chelsea Carter** and **Susan Noorzai** as part of the DSCI-D532 Final Project.

### Chelsea Carter
- Led database design, including schema creation, ER modeling, and normalization.
- Designed SQL structures for Users, Restaurants, Itineraries, Reviews, and Photos tables.
- Developed CRUD operations for core application functionality.
- Implemented data ingestion from the Yelp Open Dataset.

### Susan Noorzai
- Led database constraints and custom SQL query development.
- Created queries for average restaurant ratings, reviews, and itinerary-based lookups.
- Refined the ER diagram and validated database integrity constraints.
- Contributed to UI planning and assisted with SQL debugging.

---

## 📚 References & Resources

- [Yelp Open Dataset](https://business.yelp.com/data/resources/open-dataset/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Flask Documentation](https://flask.palletsprojects.com/)
- [Bootstrap Documentation](https://getbootstrap.com/)
- [Render Flask Deployment Guide](https://render.com/docs/deploy-flask)
- pgAdmin Documentation
- [W3Schools SQL Tutorial](https://www.w3schools.com/sql/)

