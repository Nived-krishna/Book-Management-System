Book Manager Application Deployment & Local Setup Guide


Files:

1> bookmanager : This Folder contains the Backend code of the project.

2> bookmanager-frontend : This folder contains the Frontend code of the project.


--------------------------------------------------------------------------------------------------------

1️⃣ Setting Up the Project Locally

Clone the repository:
- Use `git clone <your-repo-url>` to download the code.
- Navigate into directories: `cd bookmanager-frontend` for frontend, `cd bookmanager-backend` for backend.

Install Git:
- Required for version control.
- Check with `git --version`.

Install Node.js and npm (Frontend):
- Required to run Next.js.
- Verify installation: `node -v` and `npm -v`.

Install Java and Maven/Gradle (Backend):
- Required for Spring Boot.
- Verify with `java -version` and `mvn -v` (or `gradle -v`).

Notes:
- Keep project directories organized.
- Ensure you have permissions to install global packages if required.

--------------------------------------------------------------------------------------------------------

2️⃣ Installing Required Dependencies

Frontend:
- Run `npm install` in the frontend directory.
- Installs Next.js, React, Axios, Bootstrap, etc.
- Ensure `node_modules` folder is created.

Backend:
- Using Maven: `mvn clean install`.
- Using Gradle: `gradle build`.
- Installs Spring Boot, MongoDB driver, validation libraries.

Notes:
- Resolve any dependency version conflicts.
- Check console for errors after installation.

--------------------------------------------------------------------------------------------------------

3️⃣ Setting Up Environment Variables

Frontend:
- Create `.env.local` in root of frontend.
- Example:
```
NEXT_PUBLIC_API_URL=<deployed-backend-url>
NEXT_PUBLIC_GOOGLE_BOOKS_API_KEY=<your-key>
```
- Variables prefixed with `NEXT_PUBLIC_` are accessible in frontend code.

Backend:
- Edit `application.properties` or use `.env` file.
- Example:
```
spring.data.mongodb.uri=mongodb+srv://<user>:<password>@cluster0.mongodb.net/bookmanager
GOOGLE_BOOKS_API_KEY=<your-key>
server.port=8080
```
- Never commit credentials to Git.

**Notes:**
- Ensure keys are valid and working.
- MongoDB must allow connections from your IP or cloud service.

--------------------------------------------------------------------------------------------------------

4️⃣ Running the Application Locally

Frontend:
- Run `npm run dev` in frontend directory.
- Open browser at `http://localhost:3000`.
- Hot-reloading enabled.

Backend:
- Run `mvn spring-boot:run` in backend directory.
- Backend runs at `http://localhost:8080`.
- Test endpoints with Postman: `/api/books`.

Notes:
- Both frontend and backend must run simultaneously.
- Check browser console/network tab for errors.

--------------------------------------------------------------------------------------------------------

5️⃣ Deploying the App on a Hosting Platform

Frontend Deployment (Vercel):
- Sign up or log in to [Vercel](https://vercel.com/).
- Connect your GitHub repository containing the frontend.
- Configure build command: `npm run build` and output directory: `.next`.
- Add environment variables (`NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_GOOGLE_BOOKS_API_KEY`) in Vercel dashboard.
- Deploy and access your frontend via the provided Vercel URL.

Backend Deployment (Railway):
- Sign up or log in to [Railway](https://railway.app/).
- Create a new project and connect your GitHub repository containing the backend.
- Set build command: `mvn clean install` and start command: `java -jar target/bookmanager-0.0.1-SNAPSHOT.jar`.
- Add environment variables (`spring.data.mongodb.uri`, `GOOGLE_BOOKS_API_KEY`) in Railway dashboard.
- Railway provides a public URL for your backend API, update `NEXT_PUBLIC_API_URL` in frontend environment variables accordingly.

Notes:
- Ensure frontend points to deployed backend URL.
- Test all API endpoints after deployment.
- Use MongoDB Atlas for cloud database hosting if not using local MongoDB.

--------------------------------------------------------------------------------------------------------

6️⃣ API Documentation

Base URL: `/api/books`

| Endpoint     | Method | Input Payload | Example Response |
|--------------|--------|---------------|----------------|
| `/api/books`      | GET    | None     | `{ books: [...], totalPages: x, totalElements: y }` |
| `/api/books`      | POST   | `{ title, author, isbn, genre, rating, publicationDate, description }` | `{ uid: 'B-001', title: '...', ... }`      |
| `/api/books/:uid` | GET    | None     | `{ uid: 'B-001', title: '...', ... }` |
| `/api/books/:uid` | PUT    | `{ title, author, ... }` | `{ uid: 'B-001', title: '...', ... }` |
| `/api/books/:uid` | DELETE | None | `{ message: 'Book deleted successfully' }` |

--------------------------------------------------------------------------------------------------------

7️⃣ Database Schema (MongoDB)

Collection: `books`

Document structure:
```
{
  uid: String,        // e.g., 'B-001'
  title: String,
  author: String,
  publicationDate: String, // 'yyyy-MM-dd'
  isbn: String,       // 13 digits
  genre: String,
  rating: Number,     // 1-5
  description: String
}
```

--------------------------------------------------------------------------------------------------------

8️⃣ Folder Structure

Frontend (`bookmanager-frontend`):
- `pages/` – Next.js pages (`index.js`, `books/[uid].js`)
- `components/` – Reusable React components (`BookForm.js`)
- `public/` – Static assets (images, icons)
- `.env.local` – Environment variables for frontend

Backend (`bookmanager-backend`):
- `src/main/java/...` – Spring Boot application and controllers
- `src/main/resources/` – `application.properties` and static resources
- `pom.xml` or `build.gradle` – Dependencies and build configuration
- `.env` – Backend environment variables

---------------------------------------------------------------------------------------------------------

Additional Tips:
- Keep a `.env.example` in repositories with sample environment variables.
- Document all steps in README for future developers.
- Always backup MongoDB data before deploying changes.

